For testing, you'll need to create users manually.

    bundle exec rails c

Then:

    > User.create!({email: "guy@gmail.com", department: "magic", password: "12345678", password_confirmation: "12345678" })