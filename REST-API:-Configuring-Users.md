# New Users

To create a new user, login to the rails console using `bundle exec exec rails c production` or just `bundle exec rails c` if you're in develop mode, and then add a new user to the Users table:

    User.create(email: "newuser", password: "password")

The new user must also be added to the `role_map.yml` file located in the config directory of the application. All API users must be a part of the _api_ group. *Note:* users that access the downloads controller may also need to be in the admin group if you want them to have full access to all thumbnails.

# Existing Users

User records can be updated using standard Rails ActiveRecord methods, ex:

    user = User.find_by(email: 'David')
    user.update(name: 'Dave')

    baduser = User.find_by(email: 'BadGuy')
    baduser.destroy