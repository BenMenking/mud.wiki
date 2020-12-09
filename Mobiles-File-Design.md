<pre><code>
{
    "name": "<string>", // REQUIRED
    "descriptions": {
        {"short": "<string>"},
        {"long": "<string>"},
        {"detailed": "<string>"}
    },
    "action": [
        "<SPEC|SENTINEL|SCAVENGER|ISNPC|AWARE|AGGRESSIVE|STAY_ZONE|WIMPY|AGGR_EVIL|AGGR_GOOD|AGGR_NEUTRAL|MEMORY|HELPER|NO_CHARM|NO_SUMMON|NO_SLEEP|NO_BASH|NO_BLIND>",
        ...,
    ],
    "affects": [
        "<BLIND|INVISIBLE|DETECT_ALIGN|DETECT_INVIS|DETECT_MAGIC|SENSE_LIFE|WATERWALK|SANCUARY|GROUP|CURSE|INFRAVISION|POISON|PROTECT_EVIL|PROTECT_GOOD|SLEEP|NOTRACK|SNEAK|HIDE|CHARM>",
        ...
    ],
    "alignment": "<EVIL|NEUTRAL|GOOD>",
    