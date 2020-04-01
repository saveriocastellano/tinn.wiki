The TINN executable is also a package manager and builder for native modules.  
The package manager is inspired by `npm` and provides install/uninstall commands what work in the same fashion as the ones in `npm`. Dependencies are automatically resolved and installed/uninstalled.  
Packages can be installed locally (in the local `tinn_modules` directory in the current project) or globally (in the TINN root directory or in `TINN_PATH` if this environment variable is set).  
&nbsp;  
The TINN package manager does not have its own registry. It uses github APIs to search and download packages. This means that only github projects can be installed via the TINN package manager.  
&nbsp;  
List of supported commands:
### search ### 
Searches for a package in git.  
```sh
$ tinn search search_string
```
All packages matching `search_string` will be returned.  

### info ### 
Returns information about a package.  
```
$ tinn info package_name
```
Here `package_name` must be the name of the package or a search string (in this case the information returned corresponds to the first package matching the search string). 

** install**
Installs a package  
  
