World File Specification

# Room File Specification

`
{
    "room-name" => "<string>", // REQUIRED
    "spawn" => <boolean>,
    "description" => "<string>",
    "exits" => {
        "<dir>": {
            "target" => "<string>",
            "description" => "<string>",
            "flag" => "<string|unrestricted|normal>",
            "keywords" => [
                "<keyword1>", 
                ...
            ],
            "key-name" => "<string>",
            "extras" => [
                        
             ],
    },
    "temperature" => <integer>,
    "oxygen_level" => <integer>,
    "light_level" => <integer>,
    "env" => [
           "<string|nomob|indoors|peaceful|nomagic>",
            ...
     ],
     "terrain" => "<string|indoor>"
}
`

