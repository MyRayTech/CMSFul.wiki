You can grab the whole config array in any controller or service and even in Twig templates.

From within a controller: 

    $config = $this->getParameter('config');
    $config['sitename'];

  From the Service (can be from within the controller also): 

    $config = $this->get('cms.config');
    $config->get('sitename');

From within a template:

    {{ config('sitename') }}

