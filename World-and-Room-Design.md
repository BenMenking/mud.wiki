World File Specification

# Room File Specification

`{`
    `"room-name" => "<string>", // REQUIRED`
    `"spawn" => true || false,`
    `"description" => "<string>",`
    `"exits" => {`
        `"<dir>": {`
            `"target" => "<string>",`
            `"description" => "<string>",`
            `"flag" => "UNRESTRICTED|NORMAL",`
            `"keywords" => [`
                `"<string>", `
                `...`
            `],`
            `"key-name" => "<string>",`
            `"extras" => [`
                        
             `],`
    `},`
    `"temperature" => <integer>,`
    `"oxygen_level" => <integer>,`
    `"light_level" => <integer>,`
    `"env" => [`
           `"<DARK|DEATH|NOMOB|INDOORS|PEACEFUL|SOUNDPROOF|NOTRACK|NOMAGIC|TUNNEL|PRIVATE|GODROOM>",`
            `...`
     `],`
     `"terrain" => "<INSIDE|FIELD|CITY|FOREST|HILLS|MOUNTAINS|WATER_SWIM|WATER_NOSWIM|UNDERWATER|FLYING>"`
`}`


