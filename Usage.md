Create your new Rails project (or skip if you already have one)

    $ rails new testsite

add cmsino and cancan to Gemfile and bunlde install.

In cmsino you have **pages**, **contents** (snippets), and **common_contents** (snippets usable in more than one page). They are created in db when needed and directly by cmsino.
The structure of the database is pretty simple.
```rails
    create_table :cmsino_contents do |t|
      t.string   :page
      t.string   :name
      t.text     :text
      t.string   :type
      t.timestamps
```
and can be created my migration 

  $ rake cmsino_engine:install:migrations 
  $ rake db:migrate

Generate de basic CanCan Ability

  $ rails g cancan:ability

And give everyone all rights just for testing
purpose (can :update, :all).

In app/controllers/application_controller.rb
include CmsinoHelper and define a curent_user
method (for cancan).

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



