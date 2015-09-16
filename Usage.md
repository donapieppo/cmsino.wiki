Add cmsino to Gemfile in your Rails project and bunlde install.

In cmsino you have **pages**, **contents** (snippets), and **common_contents** (snippets usable in more than one page). They are automatically created in db when needed.

Use migration do add new tables to the databaseof your application:

    $ rake cmsino_engine:install:migrations 
    $ rake db:migrate

The control of who can modify what can be defined by 
CanCan Ability

    $ rails g cancan:ability

Give everyone all rights just for testing purpose (can :update, :all)

```
class Ability
  include CanCan::Ability

  def initialize(user)
    can :manage, :all
  end
end
```

In app/controllers/application_controller.rb
include CmsinoHelper and define a curent_user
method (needed for cancan) if you don't have one
(or use [devise](https://github.com/plataformatec/devise) gem).

For example 

``` 
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception
    
  include CmsinoHelper
end 
```

Now create a simple home page

    $ rails g controller home index

and modify app/controllers/home_controller.rb
```rails
def index
  editable_page(:home)
end
```
and app/views/home/index.html.erb
```rails
<h1>Home page</h1>
<p><%= editable_content(:main) %></p>
```
When you visit the page cmsino create the content
in database and permit you to change it.

If you add 
```js
//= require nicedit/nicEdit.js
```
you get http://nicedit.com/ menu in form.




