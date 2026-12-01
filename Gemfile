source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

# Specify your gem's dependencies in ombu_labs-hubspot.gemspec.
gemspec

group :development do
  gem 'sqlite3'
end

# The test/dummy app configures `config.assets`; Rails 7.1+ no longer bundles Sprockets.
gem 'sprockets-rails', group: [:development, :test]

# Minitest 6 moved Minitest::Mock and #stub out into the minitest-mock gem
gem 'minitest', '>= 6.1', group: :test
gem 'minitest-mock', group: :test

# To use a debugger
gem 'byebug', group: [:development, :test]
