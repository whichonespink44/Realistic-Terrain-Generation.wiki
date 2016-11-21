```

{
    "topBlock":
    {
        "block": "minecraft:sand"
    },
    "generators":
    {
        "trees":
        {
            "amountPerChunk": 0
        },
        "dead_tree": {
            "stage": "TREES",
            "type": "tree",
            "amountPerChunk": 0.2,
            "placeOn": "~field_151595_p"
        },"
		"dunegrass":
        {
            "stage": "GRASS",
            "type": "grass",
            "amountPerChunk": 6.0,
            "generationAttempts": 8,
            "with":
            {
                "block": "biomesoplenty:plant_1",
                "properties":   
                {   
                    "variant": "dunegrass"
                }   
            }
        },
        "desertgrass":
        {
            "stage": "GRASS",
            "type": "grass",
            "amountPerChunk": 12.0,
            "generationAttempts": 8,
            "with":
            {
                "block": "biomesoplenty:plant_0",
                "properties":   
                {   
                    "variant": "desertgrass"
                }   
            }
        },
        "bushes":
        {
            "stage": "FLOWERS",
            "type": "flora",
            "amountPerChunk": 8.0,
            "with":
            {
                "block": "biomesoplenty:plant_0",
                "properties":   
                {   
                    "variant": "bush"
                }   
            }
        },
        "tiny_cacti":
        {
            "stage": "FLOWERS",
            "type": "flora",
            "amountPerChunk": 0.9,
            "with":
            {
                "block": "biomesoplenty:plant_1",
                "properties":   
                {   
                    "variant": "tinycactus"
                }   
            }
        },
        "dead_bushes":
        {
            "stage": "FLOWERS",
            "type": "flora",
            "amountPerChunk": 1.0,
            "with":
            {
                "block": "minecraft:deadbush"
            }
        },
        "cacti":
        {
            "stage": "FLOWERS",
            "type": "columns",
            "amountPerChunk": 1.5,
            "generationAttempts": 3,
            "minHeight": 1,
            "maxHeight": 2,
            "with":
            {
                "block": "minecraft:cactus"
            },
            "placeOn": "~field_151595_p"
        }
    }
}
```

```

"dead_tree": {
            "stage": "TREE",
            "type": "big_tree",
            "amountPerChunk": 0.2,
            "minHeight": 5,
            "maxHeight": 12,
            "leavesState": {
                "block": "minecraft:air"
            },
            "logState": {
                "block": "biomesoplenty:log_4",
                "properties": {
                    "variant": "dead"
                }
            },
            "placeOn": "~field_151595_p"
        },

```