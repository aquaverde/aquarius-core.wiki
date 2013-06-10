#Formfield Types

# Standard formfield types

![](http://wiki.aquarius3.ch/uploads/Aquarius3/form.png)



## Entryfield

This is a standard one-line entry field. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/ef.png)



    **name** ef
    



* * *



## Multiline Entryfield

An entryfield with more than one line. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/mle.png)



    **name** mle  
    **sup1** height of the entryfields (lines)
    



* * *



## Code

An entryfield with more than one line, with Monospaced font. 



    **name** code  
    **sup1** height of the entryfields (lines)
    



* * *



## Richtext

Allow the users to enter formattet text. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/rte.png)



    **name** rte  
    **sup1** height of the entryfields (pixels), default 250
    



* * *



## File

Attach files to a content. In 'multi' mode more than one file may be attached (e.g. to create a primitive gallery). 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/files.png)



    **name** file
     :sup1: 1 -> Enable subdirectory selection
     :sup2: 1 -> Enable direct file selection via dropdown
     :sup3: path relative from FILEBASEDIR, without leading or trailing slashes. example: pictures/content
     :sup4: activate additional input field with given name -> field.description
    

* * *



## Link

Attach link to a content. In 'multi' mode more than one link may be attached (e.g. to create link list). 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/link.png)



    **name** link
     :sup2: for no target option set to 1
     :sup3: Label for 'Link'
     :sup4: Label for 'Linktext'
    



* * *



## Date

Well a date. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/date.png)



    **name** date
    



* * *



## Number (Formfield_Int)

A number, usually an integer. To store values with decimal places, supply desired precision in sup1. Note that if sup1 is zero, the value is parsed as int, and consequently cannot cross the native limits for integers. If sup1 is set, the value is kept as string, using the PHP BC Math representation. To save arbitrarly large integers, set sup1=-1. 



* * *



## Selectfield

Create a dropdown list with certain values. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/select.png)

    **name** sf  
    **sup3** comma separated list of key=value pairs (e.g. 1=one,2=two)
    



* * *



## Radiogroup

A radiogroup (user can only select one option). 

    **name** radiogroup  
    **sup3** comma separated list of possible values
     example: 1=red,2=blue,3=green
    



* * *



## Radiobool

A radiogroup (user can only select one out of two options). 

    **name** radiobool  
    **sup3** one option  
    **sup4** the other
    



* * *



## Checkbox

A single boolean checkbox (on/off) 


![](http://wiki.aquarius3.ch/uploads/Aquarius3/checkbox.png)



    **name** checkbox
    



* * *



## Multiple Input

No more implemented 



* * *



## Pointing

Defines pointings to other nodes. In 'multi' mode pointings to more than one nodes are possible. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/pointing.png)



    **name** pointing  
    **sup2** root node of the pointing  
    **sup3** levels to display (relative to sup2)  
    **sup4** comma separated list of levels to disable (relative to sup2)
    

* * *



## Pointing Legend

Defines pointings to other nodes with legend. Works only in 'multi' mode. 

![](http://wiki.aquarius3.ch/uploads/Aquarius3/pointing_legend.png)



**name** pointing  
**sup2** root node of the pointing  
**sup3** levels to display (relative to sup2)  
**sup4** comma separated list of levels to disable (relative to sup2)

    {foreach from=$pointing_legend item=pointing}
        {link node=$pointing.node}">{$pointing.legend}{/link}
    {/foreach}    

* * *



## Xref

    **name** xref  
    **multi** have to be selected
    

* * *



## Xref Selection

    **name** Xref Selection  
    **multi** have to be selected  
    **sup2** root node of the xref
    

* * *



# Module formfield types

## Archiver

### Archiving Date

    **name** archiver_archive_date  
    **sup1**  
    0: Leave archived nodes active  
    1: Deactivate archived nodes  
    **sup3**  
    Nodename or Node-ID  
    **sup4**  
    last: use last child as node  
    first: use first child as node
    



### Publishing Date

    **name** archiver_publish_date
    



* * *



# Implementation of new formfield types

Formfield-types are defined in `aquarius/core/lib/formfield/` folder. Each of these classes define two methods: 



    /** Apply formtype specific conversion prior to editing content 
     *  (called during the 'edit' command of the contentedit action)
     */
    function pre_contentedit($node, $content, $formtype, 
        $formfield, $valobject) {
    }
    
    /** Apply formtype specific conversion prior to saving content
     *  (called during the 'save' command of the contentedit action)
     */
    function post_contentedit($formtype, $field, $value, 
        $node, $content) {
        return $value;
    }

 []: http://wiki.aquarius3.ch/uploads/Aquarius3/form.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/ef.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/mle.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/rte.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/files.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/link.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/date.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/select.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/checkbox.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/pointing.png
 []: http://wiki.aquarius3.ch/uploads/Aquarius3/pointing_legend.png