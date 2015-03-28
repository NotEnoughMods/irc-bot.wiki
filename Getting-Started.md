# Getting Started

## Syntax help

**If you don't know how to interpret the command syntax:**

`<...>` represents a required argument, while `[...]` (or `[<...>]`) represents an optional argument.

Those symbols are **not** part of what you have to write. Confused? Here's an example:

**Good:**

`!lmod 1.8 ModName 1.0 http://example.com/ Some comment`

**Bad:**

`!lmod <1.8> <ModName> <1.0> [http://example.com/] [Some comment]` 

## Adding a mod
    !lmod <list> <name> <version> <url> [<comment>]

**Note:** If you're adding a mod without a stable release (only dev versions), add it with a `dev-only` version and then update its dev version, like this:

    !lmod <list> <mod> dev-only <url> [<comment>]
    !ldev <list> <mod> <version>

After adding the version, you might want to add the author, mod ID and dependencies.

## Updating a mod's version
    !lmod <list> <mod> <version>

## Updating a mod's dev version
    !ldev <list> <mod> <version>

## Updating/setting some metadata
* **Author:** `!lauthor <list> <mod> <author>`
* **Mod ID** (Forge Mod ID): `!lmodid <list> <mod> <mod_id>`
* **Comment:** `!lcomment <list> <mod> <comment>`
* **Repo:** `!lrepo <list> <mod> <repo_url>`
* **License:** `!llicense <list> <mod> <license>`
* **Link:** `!llink <list> <modname> <link>`

The commands to remove said metadata are prefixed with `rm`: `lrmauthor`, `lrmmodid`, `lrmcomment` and so on.

## Dependencies

### Adding
    !l+dep <list> <mod> <dependency>

### Removing
    !lrmdep <list> <mod> <dependency>

### Listing
    !ldeps <list> <mod>

**Deprecation note:** All "non-l" commands (commands that don't have the `list` parameter) are deprecated and will be removed in the future.

## Getting help

You can use `!help commands` to get a list of commands you have access to and `!help command_name_here` to get help on a specific command.