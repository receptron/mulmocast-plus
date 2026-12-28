# Declare the imported packages (#115)

`mulmocast-mcp` imports `graphai`, but its `package.json` does not declare it. It arrives only through `mulmocast`.

They are declared in the ranges that the lockfile already resolves, so no installed version changes here.
