This page is for remember data, that we have from server.

We've got 2 types (arrived and departure) and 3 times (yesterday, today, tomorrow).

## Query settings
`https://vvo.aero/php/ajax_xml.php?action=filter&type=(?)&date=(?)`
to this url we send parameters by GET.

Type can be "arrival" or "departure".
Date should be in `dd.mm.yyyy` format
As result we've got JSON array with all flights. If it is wrong parameters - array will be empty.

## Arrival data
Example:

![](https://user-images.githubusercontent.com/17337944/137513901-fef4746a-2523-4585-bb53-230309c1d3fa.png)

## Departure data
Example: 

![](https://user-images.githubusercontent.com/17337944/137514518-2ac0167c-8a57-4d3f-8c76-c4f1a175f147.png)
