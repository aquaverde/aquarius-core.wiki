# Dynform

[Front-end use][2] | [Back-end mechanisms][3] | [Libdynform][4] | [SQL-Tables][5] | [Actions][6] | [Templates][7] 

The dynform module (dynamic form) gives CMS users the possibility to create and edit html-forms and manage submitted data from the backend, including CSV export and removal and editing of entries. 



## Enabling dynform

Apart from enabling the dynform module, the module must know when to add dynform functionality to nodesw in the backend. To cause dynform to add form editing capabilities to nodes, the CMS-form used by the node must have the string "Dynform_node" in its title. (ugly but works) 



## Preparing the template

There are two main ways dynform is used. In the simple case, the dynform is shown for the same node it is saved for. In this case, usage is straightforward: 



    {extends basic.tpl}
    {block name="additional_content"}
    <div class="additional_content">
      {insert name="dynform_here" form_node=$node lg=$lg submit_name=$title}	
    </div>	
    {/block}
    

The Smarty insert-function 'dynform_here' provided by the Dynform module will either display the form or process the form. 

Somtimes this is not desired, however, because the site administrators would have to create a lot of forms with essentially the same content. To prevent this, and to allow administrators to reuse forms, dynforms are often created in a hidden region in the CMS, and the nodes that want to show a form have a pointing to one of the nodes where dynforms are attached. In this example, nodes have a pointing-field 'form' to a "Dynform_node": 



    {extends basic.tpl}
    {block name="additional_content"}
    <div class="additional_content">
      {insert name="dynform_here" form_node=$content->form lg=$lg submit_name=$title}	
    </div>	
    {/block}
    

Note how the submit_name is set to the title of the currently displayed node, so that dynform submission sent from different pages have a different title. 



## Content-aware Dynforms

While dynforms can be used by many nodes just by changing the 'form_node' parameter, there is often a requirement that dynforms include some elements of the currently displayed page. To that end, there are two Dynform-fields that allow this. 



1.  The "Option"-field 
2.  The "Nodelist"-field 

The Option-Field allows adding a dynform-field which will show options pulled from a given content. Let's say there is a form "Voyages" with the fields 'title', 'dates' and 'form'. Now 'title' and 'dates' are simple texst-fields and 'form' is a pointing-field. An example would be: 



    title: "Kreisverkehr am Abend"
    dates: "1.6.2020, 1.7.2020, 5.7.2020"
    form:  "1234"
    

To offer the dates as dropdown-selection in the dynform, the dynform of this node must have an "Option"-field. This dynform-field will have to name the content-field to use, in this case "dates". 

In the template, one would add the same as in the previous pointing-example: 

    {insert name="dynform_here" form_node=$content->form lg=$lg submit_name=$title content=$content}
    

Note the 'content' parameter above that provides Dynform with the content where it will get the 'dates' field from. 

The other way of including content in a dynform is through the Nodelist-Option. This is a very flexible approach, and requires some configuration. Namely, the example file aquarius/core/modules/dynform/frontend_templates/dynform.nodelist.tpl must be copied to aquarius/templates/ and edited there. The dynform field must give the "Selection node", that is the node whose children will be available in dynform.nodelist.tpl. This can be a node ID or a node name. 

 

## Back-end mechanisms

The current implementation looks if a form name starts with "Dynform_node" and if yes displays the dynform editing screen below the usual content fields. 

On every node copy or delete lib/action/node.php calls the respective hooks of libdynform (copy\_dynform, delete\_dynform). 

 

## Libdynform

dynform/lib/libdynform.php holds a helper class which provides all auxiliary processing like moving up and down of fields and blocks, getting values in the right language, copying or deleting stuff, etc. 

 

## Used tables and their structure

    **dynform**
       id
       node_id
    

this links the dynform to a given node 



    **dynform_block**
       id
       dynform_id
       name
       weight
    

Holds a block. name stores the title of the block on creation in the language the block is created in and is later used as fallback for lg's with not yet a respective entry. on block creation, also a dynform\_block\_data entry is generated. 



    **dynform_block_data**
       id
       block_id
       lg
       name
    

Block language specific name. Can be overwritten at any time. 



    **dynform_field**
       id
       block_id
       type
       name
       weight
       required
       num_lines
       width
    

Holds a field and the data which is similar for all lg entries (name stores the name on creation and is used as fallback) 



    **dynform_field_data**
       id
       field_id
       lg
       name
       options
    

Field language specific data, the same principle as for blocks. 



    **dynform_entry**
       id
       dynform_id
       lg
       time
       submitnodetitle
    

The entry structure which also saves submit-time, the language and the title of the node where it was sent from (for the special case when the same dynform is used in serveral places). 



    **dynform_entry_data**
       id
       entry_id
       field_id
       name
       value
    

The actual entry data. the name field holds the name of the dynform field in the submit language, this was implemented to keep the labeling of the data accurate over the lifetime of the form, even when a title or purpose of a field changes. Currently this feature is not in use anywhere. 

 

## Actions

There are three action classes in the dynform module: **dynform**, **dynform_menu** and **dynform_data**. Dynform\_menu is very simple and handles the CMS menu under modules (together with dynform.php in the root folder of the module). Dynform\_data handles the actions special to data displaying, CSV-exporting and entry-editing. The dynform action is the workhorse for building the form, handles adding, removing and editing blocks and fields. 

 

## Templates

Module\_dynform\_data.tpl is used to display the CMS module data overview. The templates matching dynform\_*.tpl are used for the various form administration screens like adding and removing blocks or fields or editing an entry. The templates matching df\_*.tpl are provide the entry- or edit-screens for the various field types. Templates located in the subdirectory formblocks are included from these templates. 

<< [Archiver][8] | [modules][1] | [Newsletter][9] >>

 [1]: http://wiki.aquarius3.ch/pmwiki.php/Aquarius3/Existingmodules
 [2]: #frontend_use
 [3]: #backend_mechanisms
 [4]: #libdynform
 [5]: #sql
 [6]: #df_actions
 [7]: #df_templates
 [8]: http://wiki.aquarius3.ch/pmwiki.php/Aquarius3/Archiver
 [9]: http://wiki.aquarius3.ch/pmwiki.php/Aquarius3/Newsletter