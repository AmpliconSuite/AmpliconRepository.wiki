# Home page may temporarily link to an older project version

  ## Summary

  Shortly after a project is updated or re-aggregated, the home page project table may temporarily link to the previous
  project version instead of the latest version.

  Refreshing the page—or waiting briefly—usually makes the problem disappear. This is currently an expected consequence
  of eventual-consistency reads and the project-version publication process, rather than necessarily a load-balancer
  failure.

  ## User-visible symptom

  A typical example:

  1. A new version of the PCAWG project is published.
  2. The home page still displays or links to the previous PCAWG version.
  3. Clicking the row opens the older project UUID.
  4. After additional page loads or a short delay, the home page links to the latest version.

  The old link is real: home-page links contain the immutable MongoDB _id of the version returned by the home-page
  query. Once stale HTML has been generated, clicking it reliably opens that older version.

  ## Why this happens

  ### 1. Home-page project reads prefer MongoDB replicas

  The home page queries MongoDB through collection_handle, which uses the SECONDARY_PREFERRED read preference.

  This was an intentional performance and availability choice: read traffic can be served by replicas instead of sending
  every catalog request to the primary database. The tradeoff is that replica reads are eventually consistent.

  Immediately after an update:

  Primary database:    new version is current
  Replica database:    old version may still appear current

  If the home-page request reaches the replica during this interval, the response can contain the old project UUID.

  In a typical local development environment with only one MongoDB node, SECONDARY_PREFERRED falls back to the primary.
  Consequently, this particular replica-lag behavior can be difficult or impossible to reproduce locally.

  ### 2. Publishing a new project version is not one atomic operation

  Creating a new version currently involves several database writes, including:

  1. Mark the old version as no longer current.
  2. Mark it deleted/hidden from normal listings.
  3. Insert the new current version, initially as a processing placeholder.
  4. Populate the new version after aggregation completes.

  Because these writes are separate, even a primary read can briefly encounter an intermediate state, such as no current
  version or a processing placeholder. A lagging replica can additionally continue showing the state from before the
  update began.

  ### 3. Caching can extend the visible interval

  If home-page caching is active in the deployed environment, generated HTML may retain the old UUID after MongoDB has
  caught up.

  Other possible sources of retained HTML include:

  - Per-application-instance caches
  - Browser navigation or an already-open home page
  - A proxy or CDN, if one is configured

  A load balancer can make the symptom appear intermittent by routing requests to application instances with different
  cached state. However, the load balancer does not by itself choose an old project version. The underlying stale state
  normally comes from the database read or cached HTML.

  ## Why the problem disappears

  The symptom resolves when one or more of the following occurs:

  - The MongoDB replica catches up with the primary.
  - The cached home page expires or is replaced.
  - A request reaches an application instance without the stale cache entry.
  - The browser reloads newly generated HTML.

  This explains why several clicks or refreshes can appear to “fix” the problem.

  ## Development versus production

   Environment                       Expected behavior
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Local single-node MongoDB         Replica lag generally does not apply; transient publication states may still occur
  ────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────
   Production replica set            Home-page reads can temporarily return the pre-update state
  ────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────
   Production with page caching      Old links may persist longer than the underlying database lag
  ────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────
   Multiple application instances    Requests may alternate between fresh and stale cached responses

  ## How to investigate an incident

  Record the project name, old and new UUIDs, and approximate incident time. Then check:

  - Whether a project update or re-aggregation occurred at that time
  - MongoDB/DocumentDB replica-lag metrics
  - Whether the old and new documents had the expected current and delete flags
  - Whether more than one document was marked current
  - The effective production page-cache settings and cache lifetime
  - Whether a database failover or deployment occurred
  - Whether different application instances returned different home-page HTML

  Useful infrastructure metrics include replica lag, primary read latency and CPU, connection counts, and home-page
  request latency.

  ## Current interpretation

  When this happens immediately after a project update and resolves on its own, the leading explanation is:

  Project update
      ↓
  Primary contains the latest state
      ↓
  Home page reads an older state from a replica
      ↓
  Generated or cached HTML embeds the old version UUID
      ↓
  Replica/cache catches up and the symptom disappears

  This should not automatically be classified as a load-balancer problem. The load balancer or per-instance caching may
  amplify the symptom, but replica lag and cached immutable version links are the more direct explanation.

  ## Potential improvements

  A tactical mitigation would be to serve the home-page catalog query from the primary, or use PRIMARY_PREFERRED. This
  improves normal read consistency but increases primary load and does not address cached HTML or non-atomic
  publication.

  A stronger long-term design would be:

  1. Give every project family a stable logical identifier.
  2. Make the home page link to a stable “latest version” URL.
  3. Resolve that URL using a small primary-consistent lookup.
  4. Redirect to the immutable version UUID.
  5. Atomically update the project-family current-version pointer only after the new version is ready.

  With that design, even a cached home page would contain a stable link that resolves to the latest completed project
  version when clicked.