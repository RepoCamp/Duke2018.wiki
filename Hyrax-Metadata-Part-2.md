This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740). This is the second part of the tutorial, and it assumes you've already added metadata fields to your model and form in part 1.

## Goals:

  * [Add the field to the show view](#add-the-field-to-the-show-view)
    * [Add a show feature](#add-a-show-feature)
    * [Add the new metadata field to your show feature](#add-the-new-metadata-field-to-your-show-feature)
    * [Make a custom presenter for our ETD class](#make-a-custom-presenter-for-our-etd-class)
  * [Add a field to views and solr](#add-a-field-to-view-partial-and-solr)
    * [Add your field to the solr index](#add-your-field-to-the-solr-index)
    * [Add a field to solr document](#add-the-field-to-solr_document)
    * [Add a field to the view partial](#add-the-field-to-the-view-partial)
  * [Pair exercise](#pair-exercise)

## Add the field to the show view
### Add a show feature

In part one of this tutorial, we started by writing a feature spec for making a new ETD. For part two, we're going to start by writing a feature spec for displaying an ETD.

  1. Copy [this `show_etd_spec.rb` file](https://github.com/curationexperts/emory-camp/blob/a75fb0f99eb2cd65f677c5b3cbd8854c0214d80f/spec/features/show_etd_spec.rb) to `spec/features`
  2. Run your test suite (`bundle exec rake ci`). Everything should pass.

### Add the new metadata field to your show feature

  1. Add your new metadata field to the show spec you just created. You'll need
  to add it in three places:
      1. As a let statement, where you define the value:   
         `let(:degree) { ['Bachelor of Arts with Honors'] }`
      1. In the Etd.new block
      1. In the expectations  
         See this [diff on github](https://github.com/curationexperts/emory-camp/commit/5faee9ac54f3bee16c2b79e9b06898f20bf0eb80) for what it should look like when you're done.
  2. Run your test suite again (`bundle exec rake ci`). It should fail with the
  message `Failure/Error: expect(page).to have_content etd.degree.first`.

This tells us that our test setup ran successfully (an ETD was created with a degree
field) but the show page doesn't display that field yet.

### Make a custom presenter for our ETD class

A common pattern in Hydra and Blacklight is that the application will inherit some
default behavior and we have to override it in order to make local changes. In
this case, the show behavior we want to override is coming from [the default work_show_presenter in Hyrax](https://github.com/projecthydra-labs/hyrax/blob/master/app/presenters/hyrax/work_show_presenter.rb). In order to customize our show view, we have to copy that file to our local application and make the changes there.

#### Write a custom presenter

Again, we want to write our test first.

  1. Copy the [sample etd_presenter_spec.rb](https://github.com/curationexperts/emory-camp/blob/master/spec/presenters/etd_presenter_spec.rb) to `spec/presenters/etd_presenter_spec.rb`. Note, our `degree` field has already been added to this file.
  2. Create the following in `app/presenters/etd_presenter.rb` as a starting point for our custom presenter class:
  ```ruby
    class EtdPresenter < Hyrax::WorkShowPresenter
    end
  ```
  3. Run your test suite (`bundle exec rake ci`). It will fail with the message
  `Failure/Error: it { is_expected.to delegate_method(:degree).to(:solr_document) }`
  4. Add this line to your etd_presenter.rb file:
  ```ruby
    delegate :degree, to: :solr_document
  ```
  5. Run your test suite again, and notice that our etd_presenter_spec now passes.

**For discussion:** What does it mean to say that the method has been delegated to solr_document?

#### Use our custom presenter

Now that we have a custom presenter we have to tell our ETD class to use it.

  1. Edit `app/controllers/hyrax/etds_controller.rb` and add the following line under the curation_concern_type assignment:
  ```ruby
  self.show_presenter = EtdPresenter
  ```

### Add a field to view partial and solr

#### Add your field to the solr index

  1. Edit `app/model/etd.rb` and add instructions for how the `degree` field should be indexed:
  ```ruby
    property :degree, predicate: "http://vivoweb.org/ontology/core#AcademicDegree" do |index|
      index.as :stored_searchable
    end
  ```

#### Add the field to solr_document

  1. Edit `app/models/solr_document.rb` and add this method:
  ```ruby
    def degree
      self[Solrizer.solr_name('degree')]
    end
  ```

#### Add the field to the view partial

  1. Copy [Hyrax's `app/views/hyrax/base/_attribute_rows.html.erb`](https://github.com/projecthydra-labs/hyrax/blob/master/app/views/hyrax/base/_attribute_rows.html.erb) to the same directory structure in your app
  2. Edit your newly created local copy of `_attribute_rows.html.erb` to include your metadata field:
  ```
    <%= presenter.attribute_to_html(:degree) %>
  ```
  3. Run your test suite again (`bundle exec rake ci`) and your feature test should now pass


**Note:**
You can see [all the changes made during this exercise on the github repo](https://github.com/curationexperts/emory-camp/commit/e58425f5aea3eacc6ca0acd2e31476b81e4212a5).

### Pair exercise

We added one metadata field here: degree. Choose either department or school and add a second metadata field. Or, define your own metadata field, as long as you pick something that can be a simple string.