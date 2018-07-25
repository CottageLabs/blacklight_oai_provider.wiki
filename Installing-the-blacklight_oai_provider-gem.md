## To provide the OAI-PMH service

Add the gem to your Gemfile

    gem 'blacklight_oai_provider', git: 'https://github.com/CottageLabs/blacklight_oai_provider.git', branch: 'master'

Install the gem by running

    bundle install

Run the generator to install the appropriate extensions

    bundle exec rails generate blacklight_oai_provider

  * This will install the appropriate extensions into your CatalogController, SolrDocument and routes.

  * The CatalogController in [controllers/catalog_controller.rb](https://github.com/uohull/yet-another-OAI-provider/blob/master/app/controllers/catalog_controller.rb#L5) should include the OAI provider <br/> 
    ```
    include BlacklightOaiProvider::CatalogControllerBehavior
    ``` 

  * The SolrDocument in [app/models/solr_document.rb](https://github.com/uohull/yet-another-OAI-provider/blob/master/app/models/solr_document.rb#L4) should include the following <br/>
    ```
    include BlacklightOaiProvider::SolrDocumentBehavior
    use_extension Blacklight::Document::DublinCore 
    ```

  * The routes in [config/routes.rb](https://github.com/uohull/yet-another-OAI-provider/blob/master/config/routes.rb#L2-L6) should contain a [definition for the :oai_provider concern](https://github.com/uohull/yet-another-OAI-provider/blob/master/config/routes.rb#L2) and it should be [applied within the route definition for the Blacklight catalog controller](https://github.com/uohull/yet-another-OAI-provider/blob/master/config/routes.rb#L5) <br/>
    ```
    concern :oai_provider, BlacklightOaiProvider::Routes::Provider.new

    resource :catalog, only: [:index], as: 'catalog', path: '/', controller: 'catalog' do
      concerns :oai_provider
    end
    ```

