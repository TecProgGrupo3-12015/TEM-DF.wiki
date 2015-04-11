##1- Models
##1.1 Active Record
* The order in model classes must follow the example:
``` ruby

class User < ActiveRecord::Base
  # keep the default scope first (if any)
  default_scope { where(active: true) }

  # constants come up next
  COLORS = %w(red green blue)

  # afterwards we put attr related macros
  attr_accessor :formatted_date_of_birth

  attr_accessible :login, :first_name, :last_name, :email, :password

  # followed by association macros
  belongs_to :country

  has_many :authentications, dependent: :destroy

  # and validation macros
  validates :email, presence: true
  validates :username, presence: true
  validates :username, uniqueness: { case_sensitive: false }
  validates :username, format: { with: /\A[A-Za-z][A-Za-z0-9._-]{2,19}\z/ }
  validates :password, format: { with: /\A\S{8,128}\z/, allow_nil: true}

  # next we have callbacks
  before_save :cook
  before_save :update_username_lower

  # other macros (like devise's) should be placed after the callbacks

  ...
end

```
###1.2 Active Record Queries

* Evite the strings interpolation in query of active record because it ensures against SQL Injection atacks.

``` ruby

# bad - param will be interpolated unescaped
Client.where("orders_count = #{params[:orders]}")

# good - param will be properly escaped
Client.where('orders_count = ?', params[:orders])

```
* Use `find` instead `where` only for search of a record by id

``` ruby
# bad
User.where(id: id).take

# good
User.find(id)

```

* Use `find_by` instead `where` when return only a record by attribute
``` ruby

# bad
User.where(first_name: 'Bruce', last_name: 'Wayne').first

# good
User.find_by(first_name: 'Bruce', last_name: 'Wayne')

```

* Use `find_each` when want process several records.

``` ruby

# bad - loads all the records at once
# This is very inefficient when the users table has thousands of rows.
User.all.each do |user|
  NewsMailer.weekly(user).deliver_now
end

# good - records are retrieved in batches
User.find_each do |user|
  NewsMailer.weekly(user).deliver_now
end

```

* Use `not` in search that return negation and not the “!=”;

``` ruby

# bad
User.where("id != ?", id)

# good
User.where.not(id: id)

```

##2 Time
* Dont’s use `Time.new`, instead use `Time.current`. ***Colocar exemplo do codigo***

``` ruby

# bad
Time.now # => Returns system time and ignores your configured time zone.

# good
Time.zone.now # => Fri, 12 Mar 2014 22:04:47 EET +02:00

# Very good
Time.current # Same thing but shorter.

```
