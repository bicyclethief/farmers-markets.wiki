## Database Schema
```
zipcode
--------
id
zip_code

markets
-------
id
name
zip_code_id
```


------
## Command-line Usage:
```ruby
ruby markets.rb [zip code]
```
## Return format:
```
Nearest farmer's markets:
1) [Market Name]
   [Street Address]
   [Borough], [state] [Zip Code]
   Open: [Days] [Hours]

2) ...
3) ...    
```






