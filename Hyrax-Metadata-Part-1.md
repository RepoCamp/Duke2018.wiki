This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740).

## Goals:

  * [Generate a new work type](#generate-a-new-work-type)
  * [Run a local test suite](#run-a-local-test-suite)
    * [Write a feature spec for adding an ETD](#write-a-feature-spec-for-adding-an-etd)
  * [Add a metadata field](#add-a-metadata-field)
    * [Add a new metadata field to our feature spec](#add-a-new-metadata-field-to-our-feature-spec)
    * [Add a new metadata field to our model](#add-a-new-metadata-field-to-our-model)
    * [Add a new metadata field to our form](#add-a-new-metadata-field-to-our-form)
  * [Pair exercise](#pair-exercise)


### Generate a new work type

To generate a new work type, we follow [the instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax#generate-a-work-type). In this case, our work type will be Etd (an acronym that stands for "Electronic Theses and Dissertations).

```bash
rails generate hyrax:work Etd
```

You can see the results in [the generate_etd_work branch on github](https://github.com/curationexperts/emory-camp/compare/generate_etd_work).


### Run a local test suite

In this workshop, we're going to follow the practices recommended by [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development). That means we're going to be writing automated tests for each new feature we develop. In order to do that, we first need to set up an automated test suite.

Hydra software uses [rspec](http://rspec.info/) for testing. When we generated a new Hyrax work type, we also auto-generated some rspec tests for that new work type. However, we need to do some setup before those tests will run.

1. Add rspec required gems to your Gemfile, in one of the `group :development, :test` blocks:
```ruby
  group :development, :test do
    # Call 'byebug' anywhere in the code to stop execution and get a debugger console
    gem 'byebug', platform: :mri
    gem 'capybara'
    gem 'database_cleaner'
    gem 'rspec', "~> 3.5"
    gem 'rspec-rails', "~> 3.5"
    gem 'shoulda-matchers'
  end
```
2. Run `bundle install` to make sure those gems are installed
3. Add [this `rails_helper.rb` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/spec/rails_helper.rb) to the `spec` folder
4. Add [this `spec_helper.rb` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/spec/spec_helper.rb) to the `spec folder
5. Add [this `ci.rake` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/lib/tasks/ci.rake) to `lib/tasks`
6. Run `bundle exec rake ci`. You should see your test suite run. It will have one failing test.

**Note:** You can see the outcome of these steps in [the test_suite_setup branch](https://github.com/curationexperts/emory-camp/commit/04eed5d47fcdc15797fed3d05a2c401ad77f77ae).

**For discussion:**

* Compare the structure of our `/spec` directory to our `app` directory
* What is a rake task? What kinds of jobs make good rake tasks?
* Let's read through the `ci.rake` file together. What is it doing?
* CI stands for "continuous integration". What does that mean? How might we run this automatically? (e.g., travis-ci)
* What does "pending" mean in the context of our test suite?
* What does that `Randomized with seed` line mean? What are we randomizing and why?

#### Write a feature spec for adding an ETD

Let's fix our failing test. Right now it is trying, and failing, to submit a new ETD.

1. Replace the file at `spec/features/create_etd_spec.rb` with [the create_etd.rb file on github](https://github.com/curationexperts/emory-camp/blob/add_metadata_1/spec/features/create_etd_spec.rb).
2. Make a directory called `spec/fixtures` and add [this sample thesis file on github](https://github.com/curationexperts/emory-camp/blob/add_metadata_1/spec/fixtures/emory_7tjfb-FILE) to it.
3. Run your test suite again, and it should pass this time:
```bash
bundle exec rake ci
```

**Note:** you can see the outcome of this section in [the `add_metadata_1` branch](https://github.com/curationexperts/emory-camp/tree/add_metadata_1)

**For discussion:**

* Let's read through the feature spec together. What is it doing?
* Compare this with entering the same information manually into our local development environment.
* What is a fixture object?

### Add a metadata field

An ETD, in addition to title, creator, keyword, and the metadata fields that are common
to all Hyrax objects, also has some special ETD metadata. For a thesis or dissertation,
we need to know the degree, department, and school associated with this document. Because Fedora 4 stores
content as linked data, we need to know not only the name of the field we want to add,
but also the linked data predicate we should use. In this example, we're going to add:

  * degree: http://vivoweb.org/ontology/core#AcademicDegree
  * department: http://vivoweb.org/ontology/core#AcademicDepartment
  * school: http://vivoweb.org/ontology/core#School

**For discussion:**

  * This is a real use case. Let's look at [the ticket in our issue tracker](https://waffle.io/curationexperts/laevigata/cards/58e4329a3fb2ef00880e5997).
  * What makes a good ticket?
  * How do metadata decisions get made?
  * How do you track them? See, e.g., this [spreadsheet from the Metadata Interest Working Group](https://docs.google.com/spreadsheets/d/13Y8iEqT2daThb6qqeKSsmZFKbPeDHhWGxXzfJWUAFSQ/edit#gid=854977831)

#### Add a new metadata field to our feature spec

  1. Add these lines to `spec/features/create_etd_spec.rb`, after the Keyword line:
  ```ruby
  click_link("Additional fields")
  fill_in "Degree", with: "Bachelor of Arts with Honors"
  ```
  2. Run your test suite again. It will fail with the error:
  ```ruby
  Capybara::ElementNotFound:
  Unable to find field "Degree"
  ```

#### Add a new metadata field to our model

Recall that rails uses the "mvc" or "model view controller" pattern. In order to add
a field to our ETD object, we first need to add it to the ETD model.

So far we've only been writing **feature** specs, also sometimes called integration tests.
These are a kind of automated test that exercises many parts of the application at once.
For example, our `create_etd_spec` feature is testing whether:

  1. we can create a user and log in
  2. a logged in user can access the new ETD url
  3. the expected fields are present on that page
  4. a file can be attached
  5. an ETD can be submitted without error given a set up metadata and a file
  6. a new page will be displayed saying the ETD has been submitted
  7. that new page will contain the expected metadata

In contrast, we are now going to write a **unit test**, which will only test one thing:
Whether the ETD model has a degree field.

  1. Open `spec/models/etd_spec.rb`. Notice that this is a stub test that was auto-generated
  when we created our ETD work type. Replace lines 6 - 8 (the bits inside the `RSpec.describe` block) with this:
  ```ruby
    describe "#degree" do
      context "with a new ETD" do
        it "has no degree value when it is first created" do
          etd = Etd.new
          expect(etd.degree).to be_empty
        end
      end

      context "with an ETD that has a degree defined" do
        it "can set and retrieve a degree value" do
          etd = Etd.new
          etd.degree = ["Bachelor of Arts with Honors"]
          expect(etd.degree).to eq(["Bachelor of Arts with Honors"])
        end
      end
    end
  ```
  2. Run your test suite again. Now you have two failing tests! Our unit test is
  failing with an error something like `method_missing: undefined method 'degree'`
  3. Edit `app/models/etd.rb` and add this line at the bottom of the class block:
  ```ruby
  property :degree, predicate: "http://vivoweb.org/ontology/core#AcademicDegree"

  ```
  4. Run your test suite again. Now your unit test should pass. However, your feature test is still failing.

**For discussion:**

* Why do we have feature tests and unit tests?
* What is Capybara?
* Why is the degree String in brackets?

#### Add a new metadata field to our form

Now our ETD model has the field we want to add, but that field isn't being shown on our new ETD form.

  1. As before, we will add our test first. Edit `spec/forms/hyrax/etd_form_spec.rb` and replace the parts inside the `Rspec.describe` block with:
  ```ruby
    subject { form }
    let(:etd)     { Etd.new }
    let(:ability) { Ability.new(nil) }
    let(:request) { nil }
    let(:form)    { described_class.new(etd, ability, request) }
    it "has the expected terms" do
      expect(form.terms).to include(:title)
      expect(form.terms).to include(:degree)
    end
  ```
  2. Run your test suite and notice that the etd_form_spec is now failing:
  ```
  Failure/Error: expect(form.terms).to include(:degree)
  ```
  3. Edit `app/forms/hyrax/etd_form.rb` and add this line:
  ```ruby
  self.terms += [:degree]
  ```
  4. Run your test suite again (`bundle exec rake ci`) and all your tests, including your feature test, should now pass.

**For discussion:**

  * How are the model test and the form test different? How are they the same?

**Note:**
You can see [all the changes made during this exercise on the github repo](https://github.com/curationexperts/emory-camp/commit/e3973697b846eb036bac0ea042edd90ec28b5004).

### Pair exercise

We added one metadata field here: degree. Choose either department or school and add a second metadata field. Or, define your own metadata field, as long as you pick something that can be a simple string.
