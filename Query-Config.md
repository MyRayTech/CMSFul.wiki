You can grab the whole config database in any controller or service and even in Twig templates.
No database connection information should be put in the database. Keep those config in application/config/parameters.yml

From within a controller: 

    $config = $this->getParameter('config');
    $config['sitename'];

  From the Service (can be from within the controller also): 

    $config = $this->get('cms.config');
    $config->get('sitename');
    $config->set(['key' => 'sitename', 'value' => 'CMSFul']);

From within a template:

    {{ config('sitename') }}

