<a id="github-examples" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

# GitHub Examples

Load the package

```mathematica
<<BTools`External`
```

The main function here is  ```GitHub``` , which is a general purpose wrapper encapsulating everything to do with the  ```GitHub```  API.

<a id="general-form" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## General Form

A request is generally formatted like so:

```mathematica
GitHub["Name", params...]
```

You can also specify a return format. These can be any of

* ```"HTTPRequest"```  — the  [```HTTPRequest```](https://reference.wolfram.com/language/ref/HTTPRequest.html)  to be passed

* ```"HTTPResponse"``` — the  [```HTTPResponse```](https://reference.wolfram.com/language/ref/HTTPResponse.html)  returned

* ```"ResultJSON"```  — the result imported as  ```"RawJSON"```

* ```"ImportedResult"```  — the JSON result imported as an  ```Association``` . This is default return format.

* ```"ResultObject"```  — the result imported as  ```"ResultObject"```  ( ```Success```  or  ```Failure``` )

There are also two special parameters that may be requested in place of the  ```params``` :

* ```"Function"```  — the function that constructs the  ```HTTPRequest```

* ```"Options"```  — the  ```Options```  the function takes (generally these correspond to the parameters the API will take)

### Direct API Access

For things that aren't implemented by the framework already there's a format to pass one's own requests:

```mathematica
GitHub[
  {path...},
  {params...},
  <|headers...|>,
  ops...
  ]
```

Here's an example to access the yet-unlinked  [gitignore endpoints](https://developer.github.com/v3/gitignore/) :

```mathematica
GitHub[
  {"gitignore", "templates"},
  "ResultJSON"
  ]
```

    (*Out:*)
    
    {"Actionscript","Ada","Agda","Android","AppEngine","AppceleratorTitanium","ArchLinuxPackages","Autotools","C","C++","CFWheels","CMake","CUDA","CakePHP","ChefCookbook","Clojure","CodeIgniter","CommonLisp","Composer","Concrete5","Coq","CraftCMS","D","DM","Dart","Delphi","Drupal","EPiServer","Eagle","Elisp","Elixir","Elm","Erlang","ExpressionEngine","ExtJs","Fancy","Finale","ForceDotCom","Fortran","FuelPHP","GWT","GitBook","Go","Godot","Gradle","Grails","Haskell","IGORPro","Idris","Java","Jboss","Jekyll","Joomla","Julia","KiCAD","Kohana","Kotlin","LabVIEW","Laravel","Leiningen","LemonStand","Lilypond","Lithium","Lua","Magento","Maven","Mercury","MetaProgrammingSystem","Nim","Node","OCaml","Objective-C","Opa","OracleForms","Packer","Perl","Phalcon","PlayFramework","Plone","Prestashop","Processing","PureScript","Python","Qooxdoo","Qt","R","ROS","Rails","RhodesRhomobile","Ruby","Rust","SCons","Sass","Scala","Scheme","Scrivener","Sdcc","SeamGen","SketchUp","Smalltalk","SugarCRM","Swift","Symfony","SymphonyCMS","TeX","Terraform","Textpattern","TurboGears2","Typo3","Umbraco","Unity","UnrealEngine","VVVV","VisualStudio","Waf","WordPress","Xojo","Yeoman","Yii","ZendFramework","Zephir","gcov","nanoc","opencart","stella"}

<a id="repositories" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Repositories

There are a number of requests related to repositories.  ```GitHub```  implements everything  [here](https://developer.github.com/v3/repos/)  (and if it's missing something create an issue and it will be added).

### ListRepositories

```mathematica
res = GitHub["ListRepositories", "ResultObject"]
```

    (*Out:*)
    
![github-6037695835538634234](./img/github-6037695835538634234.png)

```mathematica
res["Result"][[1, "FullName"]]
```

    (*Out:*)
    
    "b3m2a1/BugTracker"

```mathematica
GitHub["ListRepositories", "kubaPod", "ResultObject"]
```

    (*Out:*)
    
![github-5334067626686305042](./img/github-5334067626686305042.png)

### GetRepository

```mathematica
GitHub["GetRepository", "b3m2a1/BugTracker", "ResultObject"]
```

    (*Out:*)
    
![github-9190980763160638107](./img/github-9190980763160638107.png)

CreateRepository

```mathematica
GitHub["CreateRepository", "test", "ResultObject"]
```

    (*Out:*)
    
![github-682436408624264792](./img/github-682436408624264792.png)

### EditRepository

```mathematica
GitHub["EditRepository", 
  "b3m2a1/test", 
  "Name"->"test", 
  "Description"->"a test repo",
  "ResultObject"
  ]
```

    (*Out:*)
    
![github-1468544233975050217](./img/github-1468544233975050217.png)

### DeleteRepository

```mathematica
GitHub["DeleteRepository", "test", "ResultObject"]
```

    (*Out:*)
    
![github-2408365599120327791](./img/github-2408365599120327791.png)

### ListContributors

```mathematica
GitHub["ListContributors", "paclets/PacletServer", "ResultObject"]
```

    (*Out:*)
    
![github-1599169057099386970](./img/github-1599169057099386970.png)

<a id="forks" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Forks

### ListForks

```mathematica
GitHub["ListForks", "paclets/PacletServer", "ResultObject"]
```

    (*Out:*)
    
![github-4480469892653932006](./img/github-4480469892653932006.png)

### CreateFork

```mathematica
GitHub["Fork", "kubaPod/DevTools", "ResultObject"]
```

    (*Out:*)
    
![github-8331133246728507182](./img/github-8331133246728507182.png)

Delete the fork:

```mathematica
GitHub["DeleteRepository", "DevTools", "ResultObject"]
```

    (*Out:*)
    
![github-2408365599120327791](./img/github-2408365599120327791.png)

<a id="releases" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Releases

```mathematica
GitHub["CreateRelease", "Options"]
```

    (*Out:*)
    
    {"Name"->Automatic,"TargetCommitish"->Automatic,"Description"->Automatic,"Draft"->Automatic,"PreRelease"->Automatic,"Username"->Automatic,"Password"->Automatic}

```mathematica
GitHub["EditRelease", "Options"]
```

    (*Out:*)
    
    {"Name"->Automatic,"TagName"->Automatic,"TargetCommitish"->Automatic,"Description"->Automatic,"Draft"->Automatic,"PreRelease"->Automatic,"Username"->Automatic,"Password"->Automatic}

```mathematica
GitHub["DeleteRelease", "Options"]
```

    (*Out:*)
    
    {"Username"->Automatic,"Password"->Automatic}

<a id="full-listing" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Full Listing

The full listing of supported requests can be extracted from the dispatcher  ```Association``` :

```mathematica
BTools`External`Git`$GitHubActions//Keys
```

    (*Out:*)
    
    {"AddFile","BranchInfo","Clone","Configure","Create","CreateBlob","CreateIssue","CreateIssueComment","CreatePullRequest","CreateReadme","CreateReference","CreateRelease","CreateRepository","CreateTag","CurrentUser","Delete","DeleteFile","DeleteIssueComment","DeleteReference","DeleteRelease","DeleteReleaseAsset","DeleteRepository","Deployments","Edit","EditFile","EditIssue","EditIssueComment","EditRelease","EditReleaseAsset","EditRepository","Fork","GetAllReferences","GetBlob","GetCommit","GetDirectory","GetFile","GetFileSHA","GetIssue","GetReadme","GetReference","GetRelease","GetReleaseAsset","GetRepository","GetTag","GetTree","ListBranches","ListContributors","ListForks","ListIssueComments","ListIssues","ListMyRepositories","ListPullRequests","ListReleaseAssets","ListRepositories","ListUserIssues","Merge","Path","PathQ","PullRequestInfo","Push","RawPath","RawURL","Releases","RepoQ","Repositories","SVNPath","SVNURL","UpdateReference","UploadReleaseAsset","URL"}