Welcome to the gocongress project!

To get started running a development version of the gocongress website

1. install ruby and gem (rvm is recommended)
1. `git clone` this repository
1. `bundle install --without production`
1. define `ENV` variables for gmail (not committed to git for obvious reasons)
    1. `touch vendor/plugins/gmail_smtp/lib/usgc_gmail_account_info.rb`
    1. define `ENV['GMAIL_SMTP_USER']` and `ENV['GMAIL_SMTP_PASSWORD']`
1. `rails s`
1. hit `0.0.0.0:3000` in your browser
1. Start working on a story in Pivotal!