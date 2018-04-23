## Goals

  * Set up the application for RSpec
  * Run the local test suite

## Set up RSpec

In this workshop, we're going to follow the practices recommended by [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development). That means we're going to be writing automated tests for each new feature we develop. In order to do that, we first need to set up an automated test suite.

The Samvera community tends to use [RSpec](http://rspec.info/) for testing rails applications. When we generated a new Hyrax work type, we also auto-generated some RSpec tests for that new work type. However, we need to do some setup before those tests will run.

1. Ensure the RSpec-required gems are included in your `Gemfile`.  The file is found in the root of your Rails application.  Look for a block beginning with `group :development, :test do`.  The order of the gems isn't important and you may see other gems listed too.
    ```ruby
      group :development, :test do
        # Call 'byebug' anywhere in the code to stop execution and get a debugger console
        gem 'byebug', platform: :mri
        gem 'capybara', '~> 2.13'
        gem 'database_cleaner'
        gem 'rspec', "~> 3.5"
        gem 'rspec-rails', "~> 3.5"
        gem 'shoulda-matchers'
      end
    ```
1. Run bundler to make sure those gems are installed.  It's good practice to run this anytime you make changes to your `Gemfile`:  
`bundle install`
1. Add [this `rails_helper.rb` file](https://github.com/RepoCamp/ohsu2018/blob/ci_setup/spec/rails_helper.rb) to the `spec` folder
1. Add [this `spec_helper.rb` file](https://github.com/RepoCamp/ohsu2018/blob/ci_setup/spec/spec_helper.rb) to the `spec` folder
1. Add [this `ci.rake` file](https://github.com/RepoCamp/ohsu2018/blob/ci_setup/lib/tasks/ci.rake) to the `lib/tasks` folder

**Note:** You can see everything we just changed, compared to our base application, [here](https://github.com/RepoCamp/ohsu2018/compare/walkthrough...ci_setup). You can check out a version of our test application with a working test suite using  
 `git checkout ci_setup`.

## Run the test suite
### Option One: start servers as needed
*This is useful with continuous integration (CI) services like [TravisCI](https://travis-ci.org)*
1. Run the CI task. You should see a passing test suite:   
`rails ci`

### Option Two: keep test servers running in the background
*This is useful if you want to run single tests, or run tests often and don't want the overhead of starting Solr and Fedora each time*
1. In a new terminal session, start the test servers and keep them running:  
`rails hydra:test_server`
1. In your main terminal session, run your test suite  
`rails spec`
1. You can run a single test like this  
`rails spec SPEC=./spec/models/work_spec.rb:6`

## For discussion

* Compare the structure of our `/spec` directory to our `app` directory
* What is a rake task? What kinds of jobs make good tasks?
* Let's read through the `ci.rake` file together. What is it doing?
* CI stands for "continuous integration". What does that mean? How might we run this automatically? (e.g., travis-ci)
* What does "pending" mean in the context of our test suite?
* What does that `Randomized with seed` line mean? What are we randomizing and why?
