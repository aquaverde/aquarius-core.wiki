#### How to write a module

## Module setup

All modules have to be located in the `modules` subdirectory of the project path. Each module maintains the following directory structure: 



    PROJECT_PATH/modules/
      |-- mymodule
      |   |-- mymodule.php
      |   |-- mymodule.sql
      |   |-- config.php.default
      |   |-- lang
      |   |   |-- de.lang
      |   |   |-- en.lang
      |   |   `-- fr.lang
      |   |-- lib
      |   |   `-- action
      |   |       `-- mymodule.php
      |   |   `-- smarty_plugins
      |   |       `-- function.some_stuff.php
      |   |   `-- libmymodule.php
      |   `-- templates
      |       `-- mymodule.tpl
      `-- nextmodul
          |-- ...
    

Note that the module directory layout mirrors the structure within the main aquarius directory. This is by design: The module paths are added as include dirs so that aquarius class loaders (for form types and actions) find the classes without further effort. 

The file containing the module class must have the same name as the directory-name of the module: mymodule/mymodule.php. The rest of the files can have arbitrary names. But it is recommended to follow the filenames given above. 



### Purposes of the individual files:

mymodule.php
:   This is the main file of the module. It provides the module class's. This class must have the same name as the module. All initialisation is done here. This file is included by the Aquarius class at the beginning of execution. You will mainly implement the various hooks in this file (see later). 

config.php.default
:   This config just contains the default values for the module. It is \*NOT\* parsed by aquarius as those settings may be site-specific. Just copy it to the `conf.d` directory (rename it to e.g. mymodule.conf) and adjust the settings for the actual site. 

mymodule.sql
:   This contains eventual SQL statements for the module (e.g. table creation) 

lang/
:   The CMS's main languages are german (de), english (en) and french (fr). Add translations of your strings for each of these languages. 

templates/
:   Smarty looks in this directory for smarty-templates. 

lib/action/mymodule.php
:   If you need an action (aquarius-like) program it in this class (see later). 



### mymodule.php

This class represents the module it has to subclass the Module class (`lib/module.php`). The Aquarius class instantiates this class at startup. At least it contains the name and the shortname of the module: 



    var $short = "archiver";
      var $name  = "Archiver Modul";
    

The module-framework provides the possibility to let the modules do specific work at specified times during the processing of a request. The modules may register callback functions which will be executed by aquarius. This allows modules to extend and change the behaviour of Aquarius in many places. See [aquarius3_hooks][1] for more information. 

The module class has a property called \`register_hooks\` which is an array of hooks each module wants to be registered for. In this case the method named like the hook will be executed by aquarius. 

The following code shows an example of the `menu_init` hook: 



    var $register_hooks = array('menu_init', 'frontend_init', 'backend_init',
              'init_form', 'smarty_config', 'smarty_config_backend');
    
        function menu_init($menu, $lg) {
            $menu->add_entry(
                'menu_modules',
                30,
                new Menu('menu_archiver', 
                    Action::make('archiver', 'runconfirm','null')
            ));
        }
    

The smarty\_config* callbacks are implemented in the Module class, where the lang directories and template directories are added to the smarty container. If your module does not need smarty (no templates, no plugins) you do not need the smarty\_config* hooks.


## Actions



### lib/action/mymodule.php

If you need aquarius-like actions in your module this file is the right place to implement them. This action needs to subclass the ModuleAction class (`lib/moduleaction.php`). The ModuleAction class encapsulates the access to this module as the backend users can be restricted access to certain modules. 

Important here is to have a member variable with the name of the module. 



    var $modname = "archiver";
    

The rest is implemented like normal actions in aquarius.