## 1 Header

The code must contain a header in the style  `# ...` containing the class name, a brief description of it and a notice of copyright.

## 2 Comments

A single line comment must start with # character, give space and start the sentence with uper case.

```ruby
# This line is ignored by the ruby interpreter
```

Coments with more than a single line shouldn’t use block comments started with =begin and finished with =end. Instead, you must user regular comments of a single line #

``` ruby
# bad
=begin
  comment line
  another comment line
=end

# good
# comment line
# another comment line
```

### 2.1 Comment annotation
* Serve for attempt about some eventuality on code, alert for changes, improvement, insecurity in some stretch in code.
* Comment annotation is used right above some code.
* It’s written with character in uppercase, `:`, space and description.
* If it has multiple lines the description must have 2 spaces after the annotation;
```ruby
  def bar
    # FIXME: This has crashed occasionally since v3.2.1. It may
    #   be related to the BarBazUtil upgrade.
    baz(:quux)
  end

```
The annotations are listed below:
* Use `TODO` to annotate the addition of features after.
* Use `FIXME` to annotate a code broken that needs to be finished.
* Use `OPTIMIZE` to annotate a code that a affect the performance and must be improved.
* Use `HACK` to annotate a code questionable in pratice of programming and can be refactored
* User `REVIEW` to annotate if the part of code is really intelligible;
 
## 3 Variable Declaration

* In the variable declaration you must choose a related name with the action of the variable;
* Put “@” before all instance variable;
* Variables with a single name you keep writing in lowercase;
* Composed variables you keep writing in lowercase, however it is necessary use “_” between the names; 
* You must inicializate the value in variable declaration; 

## 4 Declaration of classes and interfaces

* Start creating the header;
* Declare the variables in follow order: public. protected and private;
* Declare the constructor;
* Declare the methods;

## 5 Indentation

* Use a two space indent
* End each file with a blank newline
* Use spaces around operators, after commas, colons and semicolons, around { and before }
* No spaces after (, [ or before ], )
* No spaces after !
* Keep lines fewer than 80 characters
* Leave a blank line before the method declaration;

### 5.1 Line break

When an expression will not fit on a line, break it with the following principles:
* Break after the comma, after opening the parentheses and braces.
* In case of message for objects the `.` must follow the pattern:
```ruby
  # bad - need to consult first line to understand second line
  one.two.three.
  four

  # good - it's immediately clear what's going on the second line
  one.two.three
  .four 

```
Real example:
```ruby
  quantity = Medic.all.where(speciality: speciality,               
                                              work_unit_id: id_work_unit
                                             )
                                            .size 

```
* Break before the operator
* Align the new line to the same level at the beginning of the previous row of the expression
```ruby
 params_medic_record = { :name => row[3], 
                                            :average => 0,
                                            :registry => row[2],
                                            :speciality => row[4],
                                            :department => row[1] 
                                          } 
```
* Methods with long arguments or many arguments can be stored in a variable only if the alignment in more one line has more than 80 characters and it’s messy.
```ruby
# params_medic_record is too long for be used as argument                                       #work_unit_record.medics.find_or_create_by
    params_medic_record = { 
            :name => row[3], 
            :average => 0,
            :registry => row[2],
            :speciality => row[4],
            :department => row[1] 
    } 

        # As the hashs will stay messy for the space limitation, it’s better
        # store in a hash variable. See the parentheses is aligned with the
        # method name
    medic_record = work_unit_record.medics.find_or_create_by(params_medic_record
                                                            ) # Aligned with the argument
```

* Don’t use `;` to indicate end of the instruction and line;

## 6 Sintaxe
* Declare a class with the first letter uppercase
* Declare a class with composed name using the first letter from each word with uppercase
* Don’t use the keywords `and` and `or`. Always use && and ||. Also don’t use `not`, instead use  `!`
* Don’t use parentheses in ```in/unless/while```
* Inicialize the constructor with ```def initialize ()```.

## 7 Declaration

### 7.1 Method declaration

* Use ```def``` with parentheses only it have arguments. Must omit the parentheses when the method doesn’t accept any argument.
``` ruby
  def self.some_method
    # body omitted
  end

  def some_method_with_argument(arg1, arg2)
    # body omitted
  end
```
* Use ```def self.method``` for declare singleton methods

```ruby
class TestClass
  # bad
  def TestClass.some_method
    # body omitted
  end

  # good
  def self.some_other_method
    # body omitted
  end
```

### 7.2 Declaration `case`
Indeent `when` as deep as `case`

``` ruby
  case
  when …
  when …
  else ...
  end …
```

### 7.3 Declaration `for`
Must follow the pattern:

``` ruby 
for current_iteration_number in 1..100 do
    # body omitted
end
```

Although the pattern, must evite use `for`, at less it be extremely necessary.
```ruby
arr = [1, 2, 3]

# bad
for elem in arr do
  puts elem
end

# note that elem is avaliable outside the loop `for`
elem #=> 3

# good
arr.each { |elem| puts elem }

# elem isn’t avaliable outside of each block 
elem #=> NameError: undefined local variable or method 'elem'

end
```
* Evite use `do-end` for blocks with only a line in `each`, otherwise, in blocks with more one line, use `do-end
```ruby
  names = ['Bozhidar', 'Steve', 'Sarah']

  # bad
  names.each do |name|
    puts name
  end

  # good
  names.each { |name| puts name }

  # bad
  names.select do |name|
    name.start_with?('S')
  end.map { |name| name.upcase }

  # good
  names.select { |name| name.start_with?('S') }.map { |name| name.upcase }

```

### 7.4 Declaration `if-else, if-elsif-else and unless`
``` ruby
  if some_condition
    # body omitted
  elsif some_condition
    # body omitted
  else
    # body omitted
  end
```
* Avoid multi-line ?: (the ternary operator)
* Never use unless with else

```ruby
# bad
unless success?
  puts "failure"
else
  puts "success"
end

# good
if success?
  puts "success"
else
  puts "failure"
end
```
* `unless` must been used only in negative conditions or “control flow” “||”, otherwise must been used `if-else, if-elsif-else`
* `if, if-elsif`always with `else`
* Never use `then` for `if/unless`
* Favor modifier if/unless usage when you have a single-line body
``` ruby 
# bad
  if some_condition
    do_something
  end

  # good
  do_something if some_condition
```

## 8 Naming
* Use snake_case for methods and variables.
* Use CamelCase for classes and modules.
* Use SCREAMING_SNAKE_CASE for other constants.
* Methods that return a Boolean value must end with `?`
* Methods with some risk must end with `!`

## 9 Other expressions
* Prefer %w to the literal array syntax when you need an array of strings.

``` ruby
  STATES = %w (draft, open, closed)
```

* Use symbols instead of strings as hash keys.

``` ruby
hash = { :one => 1, :two => 2, :three => 3 }
```

* Prefer string interpolation instead of string concatenation:

``` ruby
  email_with_name = "#{user.name} <#{user.email}>"
```

### 9.1 Hashs and arrays
* Prefer user `array = []` and `hash={}` instead `array = Array.new` and `hash = Hash.new` at less that be pass the parameter for constructor.
```ruby
  # ruim
  array = Array.new
  hash = Hash.new

  # bom
  array = []
  hash = {}

```

### 9.2 Numbers
* For big numbers it’s better declare its literal because it’s more easy to interpret
```ruby
  # ruim
  number = 1000000
  # bom
  number = 1_000_000

```
Reference
* [Ruby Style Sheet](https://github.com/bbatsov/ruby-style-guide) 
* [Ruby Style Sheet Guide Git](https://github.com/styleguide/ruby)

