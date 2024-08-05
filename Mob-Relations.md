As of version 1.2.0, a config option called `mob_relations` was introduced. This allows you to control how mobs attacking with Better Combat attacks interpret indirect targets in their attack hitbox.

JSON Format:

* `mob_relations`: The config option. A map of Entity IDs to mob relation maps. Entries are comma-separated.
    * An entry made of a mapping of an Entity ID to a mob relation map.
        * An <a href="https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities" target="_blank" rel="noreferrer noopener">Entity ID</a>.
        * A mob relation map, in string JSON format (all quotation marks surrounding fields in this string JSON must be prefixed by a `\`).
            * An entry made of a mapping of an Entity ID to a target relation.
                * An Entity ID.
                * A target relation. Valid values are `FRIENDLY`, `NEUTRAL`, `HOSTILE`. Case is flexible.
                    * Note: Currently, `FRIENDLY` does not do anything different than `NEUTRAL`, as mobs will damage their AI attack target regardless of any specified mob relation. In the future, this may change, so for now it is recommended to use `NEUTRAL` if you want any indirectly hit targets to not be damaged by the mob.

**Example:**

```
"mob_relations": {
    "minecraft:piglin": "{
        \"minecraft:piglin\":\"NEUTRAL\",
        \"minecraft:piglin_brute\":\"NEUTRAL\"
    }",
    "minecraft:piglin_brute": "{
        \"minecraft:piglin\":\"NEUTRAL\",
        \"minecraft:piglin_brute\":\"NEUTRAL\"
    }"
}
```

To validate your config option entry, use <a href="https://jsonlint.com/" target="_blank" rel="noreferrer noopener">JSONLint</a>.