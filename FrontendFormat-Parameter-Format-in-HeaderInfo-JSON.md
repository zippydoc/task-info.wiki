### Table of Contents 
1. [About](#about)
2. [Parameter Format](#parameter-format)
3. [Additional parameters for each category](#additional-parameters-for-each-category)
4. [Possible values for each additional parameter](#possible-values-for-each-additional-parameter)
4. [Common parameters](#common-parameters)


# About
This describes the JSON format specifically for "frontendFormat" object in Header Info.

# Parameter Format
Example of Header Info JSON with "frontendFormat".
```
[
  {
    "colSpan": "1",
    "isEncrypt": false,
    "rowNumber": 1,
    "cellValues": "Customer",
    "headerLevel": 1,
    "columnNumber": 1,
    "backendFormat": null,
    "frontendFormat": null
  },
  {
    "colSpan": "2",
    "isEncrypt": false,
    "rowNumber": 1,
    "cellValues": "NewColumn",
    "headerLevel": 1,
    "columnNumber": 2,
    "backendFormat": null,
    "frontendFormat": {
      "category": "number",
      "decimal_places": "2",
      "use_1000_separator": "true",
      "1000_separator": "."
    }
  },
  {
    "colSpan": "1",
    "isEncrypt": false,
    "rowNumber": 1,
    "cellValues": "Customer",
    "headerLevel": 1,
    "columnNumber": 1,
    "backendFormat": null,
    "frontendFormat": ""
  },
]
```
If "frontendFormat" is null or empty string(""), then Excel doesn't need to format the column.
If it's neither null nor empty string, "category" key is compusory. 

### possible "category" values
```
"number"
"percentage"
"currency"
"date"
"text"
```

Other keys like "decimal_places" and "use_1000_separator" are optional depending on the "category" value.
Below describes the "category" values and optional keys and values.

# Additional parameters for each category

### "number" category
For "number" category, it has additional keys "decimal_places", "use_1000_separator" and "1000_separator".
```
"frontendFormat": {
  "category": "number",
  "decimal_places": "2",
  "use_1000_separator": "true",
  "1000_separator": ","
}
```
What values each can have is described in next chapter.

### "percentage" category
For "percentage" category, it has additional keys "decimal_places", "use_1000_separator" and "1000_separator".
```
"frontendFormat": {
  "category": "percentage",
  "decimal_places": "4",
  "use_1000_separator": "true",
  "1000_separator": "."
}
```

### "currency" category
For "currency" category, it has only additional "decimal_places", "use_1000_separator", "1000_separator" and "currency_symbol".
```
"frontendFormat": {
  "category": "currency",
  "decimal_places": "2",
  "use_1000_separator": "true",
  "1000_separator": ",",
  "currency_symbol": "euro"
}
```

### "date" category
For "date" category, it has only additional "date_format" key.
```
"frontendFormat": {
  "category": "date",
  "date_format": "mm/dd/yyyy"
}
```

### "text" category
For "text" category, it has no additional key.

# Possible values for each additional parameter

### "decimal_places" parameter

A integer between 0 and 9

Example:
```
"decimal_places": "2"
```

### "use_1000_separator" parameter

```
"true"
"false"
```

Example:
```
"use_1000_separator": "true"
```

### "1000_separator" parameter

```
"."
","
```

Example:
```
"1000_separator": "."
```

### "currency_symbol" parameter

```
"dollar"   : Excel format: $
"euro"     : Excel format: €
"pound"    : Excel format: £
"yen"      : Excel format: ¥ (Yen, currency of Japan)
"colon"    : Excel format: ₡ (Colón, currency of Costa Rica)
"naira"    : Excel format: ₦ (Naira, currency of Nigeria)
"rupee"    : Excel format: ₨ (Rupee, currency of India)
"rupie"    : Excel format: ₹ (Rupee, currency of India)
"won"      : Excel format: ₩ (Won, currency in South Korea and North Korea)
"hebrew"   : Excel format: ₪ (Currency of Israel)
"dong"     : Excel format: ₫ (Currency of Vietnam)
"kip"      : Excel format: ₭ (Kip, currency of Laos)
"mongolia" : Excel format: ₮ (Currency of Mongolia)
"peso"     : Excel format: ₱ (Peso, currency of the Philippines)
"guarani"  : Excel format: ₲ (Guaraní, currency of Paraguay)
"hryvnia"  : Excel format: ₴ (Hryvnia, currency of Ukraine)
"tenge"    : Excel format: ₸ (Tenge, currency of Kazakhstan)
"lira"     : Excel format: ₺ (Lira, currency of Turkey)
"manat"    : Excel format: ₼ (Manat, currency of Azerbaijan)
"rubles"   : Excel format: ₽ (Rubles, currency of Russia)
"lari"     : Excel format: ₾ (Lari, currency of Georgia)
"bitcoin"  : Excel format: ₿ (Bitcoin, crypto currency)
```

Example:
```
"currency_symbol": "dollar"
```

### "date_format" parameter

```
"mm/dd/yyyy" (Excel format: 3/14/2012)
"D, M dd, Y" (Excel format: Wednesday, March 14, 2012)
"yyyy-mm-dd" (Excel format: 2012-03-14)
"m.dd.yyyy" (Excel format: 3.14.2012)
"m.dd.yy" (Excel format: 3.14.12)
"dd.m.yyyy" (Excel format: 14.3.2012)
"dd.m.yy" (Excel format: 14.3.12)
"M dd, Y" (Excel format: March 14, 2012)
"dd-mm-yyyy" (Excel format: 14-03-2012)
"mm-dd-yyyy" (Excel format: 03-14-2012)
"dd-mm-yy" (Excel format: 14-03-12)
"mm-dd-yy" (Excel format: 03-14-12)
```

Example:
```
"date_format": "yyyy-mm-dd"
```

# Common Parameters
The following parameters doesn't depend on the `category` value. All the parameters are optional.

### `cellFontSize` parameter

A integer between 0 and 100

Example:
```
"cellFontSize": "10"
```

### `cellFontBold` parameter

```
"true"
"false"
```

Example:
```
"cellFontBold": "false"
```

### `cellFontColor` parameter

RGB value for text color of cells

Example:
```
"cellFontColor": "#000000"
```

### `cellFontName` parameter

Font name of cells

Example:
```
"cellFontName": "Arial"
```

### `cellFontItalic` parameter

```
"true"
"false"
```

Example:
```
"cellFontItalic": "false"
```

### `cellInteriorColor` parameter

RGB value for background color of cells

Example:
```
"cellInteriorColor": "#FFFFFF"
```

### `cellBorderColor` parameter

RGB value for border color of cells

Example:
```
"cellBorderColor": "#000000"
```