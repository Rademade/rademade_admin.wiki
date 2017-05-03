### How to install

1. Add gem `rademade_admin` to Gemfile (and `bcrypt` for secure passwords)

    <sub># app/Gemfile</sub>
    ```ruby
       gem 'rademade_admin', github: 'Rademade/rademade_admin', :branch => 'feature/rails-5'
       gem 'bcrypt', '~> 3.1.7'
    ```
    >bundle
2. Update `config/initializers/assets.rb` and install assets:

    <sub># app/config/initializers/assets.rb</sub>

       Rails.application.config.assets.precompile += %w(rademade_admin.css rademade_admin.js)
    >rake rademade_admin:bower:install
3. Mount rails engine at `routes.rb`

    <sub># app/config/routes.rb</sub>

       mount RademadeAdmin::Engine => '/admin'
4. Create User model (`email` field required)
    >rails g model User email password_digest

    <sub># app/models/user.rb</sub>

       include RademadeAdmin::UserModule
       has_secure_password
5. Add rademade_admin initializer
    >touch config/initializers/rademade_admin.rb

    <sub># app/config/initializers/rademade_admin.rb</sub>

       RademadeAdmin.configure do |config|
         config.admin_class = User
       end
6. Create admin controller
    >mkdir app/controllers/rademade_admin

    >touch app/controllers/rademade_admin/users_controller.rb

    <sub># app/controllers/rademade_admin/users_controller.rb</sub>

       class RademadeAdmin::UsersController < RademadeAdmin::ModelController
       end
7. Add admin_resources to `routes.rb`

    <sub># app/config/routes.rb</sub>

       namespace :rademade_admin, :path => 'admin' do
         admin_resources :users
       end
8. Finalizing
    >rails s

    > #and don't forget to create first User through `rails c`

Welldone!

**Enjoy** [rademade_admin](http://localhost:3000/admin/login)