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