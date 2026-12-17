# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

group :development, :test do
  gem 'aigcm'
  gem 'debug_me'
  gem 'flay'
  gem 'flog'
  gem 'minitest', '~> 5.16'
  gem 'minitest-reporters'
  gem 'rake', '~> 13.0'
  gem 'reek'
  gem 'rubocop'
  gem 'simplecov'
end

# tokenizers (a dependency of fastembed) has no release that builds on Ruby 4.1
# yet. Upstream master already carries the fix (magnus 0.9, rb-sys 0.9.130);
# this temporary fork's ruby-4.1 branch tracks it. Building from git needs a
# Rust toolchain, so older Rubies keep using the precompiled release.
# Remove once tokenizers > 0.7.0 is released.
if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new('4.1')
  gem 'tokenizers', github: 'MadBomber/robot_lab-tokenizer', branch: 'ruby-4.1'
end
