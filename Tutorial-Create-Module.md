Create new App or Module
---
In this tutorial, we will create very simple app or module.  

## Requirement structure
For every basic structure module is require:
1. package.json
2. LICENSE.md
3. README.md
4. MainClass.php >> Assume this is your main class
5. mainclass.router.php >> Assume this is router for your main class

### Begin to create module first_mod
Now we start to create first module name **first_mod**  
Folder name is **first_mod**  
And namespace will be **modules/first_mod** because namespace should following the folder name

#### 1. Create file package.json
Here is the minimum structure of **package.json**
```json
{
    "package": {
        "name": "FirstMod",
        "url": "https://github.com/aalfiann/reslim-modules-first_mod",
        "description": "This is my first reslim modules",
        "version": "1.1",
        "require": {
            "reSlim": "1.9.0"
        },
        "license": {
            "type": "MIT",
            "url": "https://github.com/aalfiann/reslim-modules-first_mod/blob/master/LICENSE.md"
        },
        "author": {
            "name": "M ABD AZIZ ALFIAN",
            "url": "https://github.com/aalfiann"
        }
    }
}
```
Explanation:  
1. package->name : This is your project name
2. package->url : This is your project url
3. package->description : This is your project description
4. package->version : This is your project version
5. package->require : This to set what is the minimum reslim version for your project requirement
6. package->license->type : This is the type of the license. Ex. MIT, Apache2, etc.
7. package->license->url : This is the url of the license.
8. package->author->name : This is the name of the author project
9. package->author->url : This is the url to contact the author

Note:  
If your project require other module, just add this in package.json  
```json
"dependency": [
    "modules/othermodule1",
    "modules/othermodule2",
    "modules/othermodule3"
]
```

#### 1. Create file FirstMod.php
This is your main class **FirstMod**
```php
<?php
namespace modules\first_mod;                        //Make sure namespace is same structure with parent directory
use \classes\Auth as Auth;                          //For authentication internal user
use \classes\JSON as JSON;                          //For handling JSON in better way
use \classes\CustomHandlers as CustomHandlers;      //To get default response message
use PDO;                                            //To connect with database
	/**
     * This is my First Modules class
     *
     * @package    modules/first_mod
     * @author     M ABD AZIZ ALFIAN <github.com/aalfiann>
     * @copyright  Copyright (c) 2018 M ABD AZIZ ALFIAN
     * @license    https://github.com/aalfiann/reSlim-modules-first_mod/blob/master/LICENSE.md  MIT License
     */
    class FirstMod {
        //database var
        protected $db;
        //base var
        protected $basepath,$baseurl,$basemod;
        //master var
		var $username,$token;
        
        //construct database object
        function __construct($db=null) {
            if (!empty($db)) $this->db = $db;
            $this->baseurl = (($this->isHttps())?'https://':'http://').$_SERVER['HTTP_HOST'].dirname($_SERVER['PHP_SELF']);
            $this->basepath = $_SERVER['DOCUMENT_ROOT'].dirname($_SERVER['PHP_SELF']);
            $this->basemod = dirname(__FILE__);
        }
        //Detect scheme host
        function isHttps() {
            $whitelist = array(
                '127.0.0.1',
                '::1'
            );
            
            if(!in_array($_SERVER['REMOTE_ADDR'], $whitelist)){
                if (!empty($_SERVER['HTTP_CF_VISITOR'])){
                    return isset($_SERVER['HTTPS']) ||
                    ($visitor = json_decode($_SERVER['HTTP_CF_VISITOR'])) &&
                    $visitor->scheme == 'https';
                } else {
                    return isset($_SERVER['HTTPS']);
                }
            } else {
                return 0;
            }            
        }
        //Get modules information (no database required)
        public function viewInfo(){
            return file_get_contents($this->basemod.'/package.json');
        }
        //Determine token validation (required database)
        public function checkToken(){
            if (Auth::validToken($this->db,$this->token,$this->username)){
                $data = [
                    'status' => 'success',
                    'code' => 'RS304',
                    'message' => CustomHandlers::getreSlimMessage('RS304')
                ];
            } else {
                $data = [
	    	    'status' => 'error',
		    'code' => 'RS401',
        	    'message' => CustomHandlers::getreSlimMessage('RS401')
		];
            }
            return JSON::safeEncode($data,true);
	    $this->db= null;
        }
    }
```