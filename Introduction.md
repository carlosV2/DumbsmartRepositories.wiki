## Dumbsmart Repositories

This project is meant to provide a layer in between your project and a collection of fake repositories
so that each document is stored into its own repository regardless if it was persisted as a relation for
another object.
This layer is designed to be used on testing environments or on low data-level-access applications. Using this
project in production is totally discouraged.

## Why?

When using fake repositories is common to use functions like `serialize` or `json_encode` in order to make
data easily persistable. The side effects of this methods is that related documents are stored along with
the parent document so if you query this document in its own repository produces no results and modifying
its data means to load any potential document that relates with the one that must me modified.
This is usually not a problem for small projects but on large projects, data used to be complex enough to
have annoying issues due to this. 