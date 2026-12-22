# frozen_string_literal: true

ruby ENV['CUSTOM_RUBY_VERSION'] || `cat .ruby-version`.chomp
source 'https://rubygems.org'

gem 'rails'

gem 'activeadmin'
gem 'bower-rails'
gem 'carrierwave'
gem 'coffee-rails'
gem 'devise'
gem 'draper'
gem 'fog-aws'
gem 'kaminari'
gem 'mini_magick'
gem 'nokogiri'
gem 'pg'
gem 'puma'
gem 'rack-timeout'
gem 'responders'
gem 'sass-rails'
gem 'select2-rails'
gem 'uglifier'
gem 'unf'
gem 'utf8-cleaner'

group :test, :development do
  gem 'capybara'
  gem 'dotenv-rails'
  gem 'factory_girl_rails'
  gem 'faker'
  gem 'pry'
  gem 'rb-readline'
  gem 'rspec-rails'
end

group :test do
  gem 'capybara-screenshot'
  gem 'codeclimate-test-reporter', require: false
  gem 'database_cleaner'
  gem 'poltergeist'
  gem 'shoulda-matchers'
  gem 'simplecov'
  gem 'webmock'
end

group :development do
  gem 'bullet'
  gem 'foreman'
  gem 'guard'
  gem 'guard-livereload'
  gem 'guard-rspec', require: false
  gem 'newrelic_rpm'
  gem 'overcommit'
  gem 'rb-fchange', require: false
  gem 'rb-fsevent', require: false
  gem 'rb-inotify', require: false
  gem 'rubocop', require: false
  gem 'spring'
  gem 'spring-commands-rspec'
end

group :production do
  gem 'bugsnag'
  gem 'hiredis'
  gem 'rails_12factor'
  gem 'readthis'
  gem 'skylight'
end
