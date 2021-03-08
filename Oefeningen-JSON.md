De voorbeelden komen van [Json.org](https://json.org/example.html)

# Voorbeeld 1

Probeer zowel in JavaScript als in C#:

 * vervang de waarde van `"GlossList"` door iets anders


```javascript
{
    "glossary": {
        "title": "example glossary",
		"GlossDiv": {
            "title": "S",
			"GlossList": {
                "GlossEntry": {
                    "ID": "SGML",
					"SortAs": "SGML",
					"GlossTerm": "Standard Generalized Markup Language",
					"Acronym": "SGML",
					"Abbrev": "ISO 8879:1986",
					"GlossDef": {
                        "para": "A meta-markup language, used to create markup languages such as DocBook.",
						"GlossSeeAlso": ["GML", "XML"]
                    },
					"GlossSee": "markup"
                }
            }
        }
    }
}
```

# Voorbeeld 2
```
{
  "Id" : 1095,
  "Naam" : "Jeroen Groothals",
  "Gehuwd" : false
}
```

 * Parse het json fragment in C# en schrijf een zin met de informatie in het document voluit in de console. 
   * Gebruik eerst `dynamic`
   * Maak daarna een klasse in C# waarmee je het JSON-fragment kan parsen




