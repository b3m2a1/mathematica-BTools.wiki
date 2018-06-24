<a id="custom-symbol-page" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Custom Symbol Page

We'll build custom documentation for the function  ```PacletInstall```

First we open a template for it:

```mathematica
temp=DocGen["SymbolPage", PacletInstall, Method->"Template"]//CreateDocument
```

![symbolpage-5778284418044881266](./img/symbolpage-5778284418044881266.png)

Then we edit the call signatures to be a bit more helpful:

![symbolpage-7961018109066995051](./img/symbolpage-7961018109066995051.png)

(The differently styled cells are simply inline cells. They will be appropriately converted.)

Next we can play with the details:

![symbolpage-2608699212668213311](./img/symbolpage-2608699212668213311.png)

Add some examples:

![symbolpage-2921825495856490040](./img/symbolpage-2921825495856490040.png)

Note the orange brackets—these indicate that we're making examples cells. If you use  the wrong cell style you can change it in the  ```"Insert Style"```  menu in the top bar. The In-and-Out labels on the left were changed using the  ```"Insert Object"```  menu.

Finally we'll change the linked content on the bottom:

![symbolpage-5334310472412684969](./img/symbolpage-5334310472412684969.png)

And now we can build our page a few ways. The most basic is to just use the  ```"Generate"```  button in the top bar and select  ```"Ref Page"``` :

![symbolpage-1316293891126157419](./img/symbolpage-1316293891126157419.png)

If we want more control we can also generate it via the  ```DocGen```  function:

```mathematica
DocGen["SymbolPage", Evaluate@temp, CellContext->Notebook]
```

    (*Out:*)
    
![symbolpage-22969401790492181](./img/symbolpage-22969401790492181.png)

This allows us to directly save this in a different location

```mathematica
DocGen["SymbolPage", Evaluate@temp, 
  CellContext->Notebook,
  Method->{"Save", Directory->$TemporaryDirectory}
  ]
```

    (*Out:*)
    
    {{"/private/var/folders/9t/tqc70b7d61v753jkdbjkvd640000gp/T/ReferencePages/Symbols/PacletInstall.nb"}}

And we can save without the path extension parts:

```mathematica
fil=
  DocGen["SymbolPage", Evaluate@temp, 
    CellContext->Notebook,
    Method->{"Save", Directory->$TemporaryDirectory, Extension->False}
    ][[1, 1]]
```

    (*Out:*)
    
    "/private/var/folders/9t/tqc70b7d61v753jkdbjkvd640000gp/T/PacletInstall.nb"

<a id="extended-example-from-scratch" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Extended Example from Scratch

We can also make these entirely from scratch. First we'll make a new notebook and set its stylesheet to  ```BTools › DocGen``` .

![symbolpage-394319347597541882](./img/symbolpage-394319347597541882.png)

We can then go to the  ```Template › Symbol Page```  in the docked menu and get a sample template page to build off of.

![symbolpage-130806829531108770](./img/symbolpage-130806829531108770.png)

Then we can edit this in pieces

### Usage Templates

We can simply edit these cells however we like. The usage cell is split into a call signature cell (top) and a usage text (bottom):

![symbolpage-5157912821044212046](./img/symbolpage-5157912821044212046.png)

We can see how we're doing here by selecting the cell-brack on this entire  ```Example```  section and going up to  ```Generate › Ref Page```  in the top-menu. After we select this, we can simply click the button on the left to get a regenerated page.

![symbolpage-5316593160666113119](./img/symbolpage-5316593160666113119.png)

We can see how this formats nicely and the  ```Example```  gets a ref-link attached to it. If we had another function in there it would get that too. Or if we put it in the text in an inline cell (made with Command-9) that would  *also*  get a ref-link. Here's an example of that:

![symbolpage-8242206570899396312](./img/symbolpage-8242206570899396312.png)

That link is fully functional and will open up the  [```ExampleData```](https://reference.wolfram.com/language/ref/ExampleData.html)  ref page when clicked.

We can add more usage templates by either copying and pasting or going to  ```Insert Style › UsageInput```  and  ```Insert Style › UsageText``` . 

Alternately, the default cell style after a  ```"DocSection"```  style cell is  ```"UsageInput"```  and pressing  ```"Enter"```  in a  ```"UsageInput"```  cell makes a new  ```"UsageText"```  cell. Many parts of the stylesheet work like this to try to streamline the documentation writing process.

There is nothing preventing one from putting usages for multiple functions in a single page for compactness. e.g.: 

![symbolpage-4820173354728273942](./img/symbolpage-4820173354728273942.png)

Note that I had to give a definition to  ```Example2```  (which I just did with a  ```DownValue``` ) before it would get the ref-link.

### Function Details

The  ```"Details"```  in the final page are anything with the right styles. Generally these will come after the  ```"DetailsSection"```  cell for streamlined usage. The supported styles are:

* ```"DetailsItem"```

* ```"DetailsRow"```

* ```"DetailsColumn"```

These will come naturally if you start typing beneath a  ```"DetailsSection"```  cell (which is provided in the template).

The  ```"DetailsItem"```  cell is the default. Pressing  ```"*"```  in an space under a  ```"DetailsSection"```  cell will make a  ```"DetailsRow"```  cell. Pressing  ```"Enter"```  in a  ```"DetailsRow"```  cell makes a  ```"DetailsColumn"```  and pressing   ```"Enter"```  in a  ```"DetailsColumn"```  makes a new  ```"DetailsColumn"``` . Pressing  ```"Backspace"```  in any of these will go back up the chain.

The  ```"DetailsRow"```  and  ```"DetailsColumn"```  cells get turned into tables in the  ```"Details"```  section of the page. Here's an example:

![symbolpage-3762729214727620892](./img/symbolpage-3762729214727620892.png)

This turns into these:

![symbolpage-8448335669903950122](./img/symbolpage-8448335669903950122.png)

![symbolpage-8109956803260694636](./img/symbolpage-8109956803260694636.png)

Up to 2 columns are supported by the documentation stylesheet.