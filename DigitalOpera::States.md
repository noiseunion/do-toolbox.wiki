States is a helper to easily add states select.

*NOTE:* This file is not included by default. To include in a project add this `require 'digital_opera/states'` in your application.rb file.

### to_collection
This will return a collection of states for use in selects.

##### Examples
```ruby
collection_select(:post, :author_id, DigitalOpera::States.to_collection, :id, :name_with_initial, prompt: true)
```

```ruby
DigitalOpera::States.to_collection
# ==> [['Alabama', 'AL'],['Alaska', 'AK'],...]
```

### abbreviations
Returns an alphabetical array of state abbreviations

##### Example
```ruby
DigitalOpera::States.abbreviations
```

### names
Returns an alphabetical array of state names

##### Example
```ruby
DigitalOpera::States.names
```

### find_name_by_abbreviation(abbr)
Finds a state name by abbreviation

##### Params

- `abbr` - string or symbol

##### Example
```ruby
DigitalOpera::States.find_name_by_abbreviation('KY')
# ==> 'Kentucky'
```

### find_abbreviation_by_name(name)
Finds a state abbreviation by name

##### Params

- `name` - string or symbol

##### Example
```ruby
DigitalOpera::States.find_name_by_abbreviation('Minnesota')
# ==> 'MN'
```

### to_hash
Returns a hash of states

##### Example
```ruby
DigitalOpera::States.to_hash
# ==> {'AL':'Alabama','AK','Alaska',...}
```