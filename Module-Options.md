## Configuration Options
- pgConfig **(required)**: An object or string that will be passed to the pg library and used to connect to a PostgreSQL backend, OR a pg.Pool to use.
- schema *(optional)*: A string, or array of strings, which specifies the PostgreSQL schema(s) you choose to expose via PostGraphile (Defaults to 'public')
- playground *(optional)*: set this to true to enable the playground interface (Defaults to `false`)
- playgroundRoute *(optional)*: override the playground's route (Defaults to `/playground`)

**NOTE:** Visit PostGraphile's [documentation](https://www.graphile.org/postgraphile/usage-library/) to see additional configuration options that can be set.