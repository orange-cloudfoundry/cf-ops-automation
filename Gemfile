source 'https://rubygems.org'

ruby '3.4.11'
gem 'rhcl', '~> 0.1.0'
gem 'ostruct', '~> 0.6', '>= 0.6.3'
gem "openssl", "~> 4.0", ">= 4.0.2"

group :development do
  gem 'docker_registry2', '~> 1.19.0' # https://rubygems.org/gems/docker_registry2
  gem 'git', '~>5.7', '>= 5.7.1' # https://rubygems.org/gems/git
  gem 'github_changelog_generator', '~> 1.18.0' # https://rubygems.org/gems/github_changelog_generator
  gem 'faraday-retry', '~> 2.4' # retry middleware for github_changelog_generator on transient GitHub connection errors
  gem 'mdl', '~>0.18.1'
  gem 'rake', '~>13.4', '>= 13.4.2'
  gem 'reek', '~> 6.6.0'
  gem 'rubocop', '~> 1.92.2'
  gem 'rubocop-rspec', '~> 3.10', '>= 3.10.2'
end

group :test do
  gem 'cucumber'
  gem 'rspec', '~> 3.13.2'
  gem 'rspec-rerun'
  gem 'simplecov', '~> 1.3.2'
  gem 'csv' #required by ./spec/tasks/repackage_boshreleases_fallback/task_spec.rb and ruby 3.4.4
end
