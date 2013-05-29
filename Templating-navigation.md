# Navigation

## Navigation

[1 level][1]  
[2 levels][2]  
[Nested, 2 levels (menu)][3]  
[Nested, 3 levels (list)][4]  
[Language Switch][5]  


 

### Navigation, 1 level

    <ul class="mainNav">
            {strip}
                {list childrenof=root hide=home,impressum honor_show_in_menu=true}
                    <li>{link node=$item.node class=",on"}{$title}{/link}</li>
                {/list}
            {/strip}
        </ul>
    

 

### Navigation, 2 levels

    <ul class="mainNav">
            {strip}
                {list childrenof=root hide=home,impressum}
                    <li>{link node=$item.node class=",on"}{$title}{/link}
                    {if $item.active}
                        <ul class="subNav">
                            {list childrenof=$item.node honor_show_in_menu=true}
                                <li>{link node=$item.node class=",on"}{$title}{/link}</li>
                            {/list}
                        </ul>
                    {/if}
                    </li>
                {/list}
            {/strip}
        </ul>
    

 

### Nested navigation, 2 levels (with menu)

    <div id="nav">{strip}
            {menu active=$node boxed=true depth=2 purge=true}
                {if $entry.levelhead}
                    {if $entry.depth == 1}<div><div>{/if}
                        <ul class="{if $entry.depth == 0}main{else}sub{/if}Nav">
                {/if}
                {if $entry.node}
                    {if !$entry.first && $entry.depth == 0}
                        </li>
                    {/if}
                    {if $entry.depth == 1 && $entry.first}
                        <li{if $entry.active} class="on"{/if}>
                    {elseif $entry.depth != 1}
                        <li{if $entry.active} class="on"{/if}>
                    {/if} 
                    {if $entry.depth == 1 && $entry.active}
                        <span class="on">
                    {/if}
                    {link node=$entry.node}{$entry.node->get_contenttitle()}{/link}
                {/if}
                {if $entry.depth == 1 && $entry.active}
                    </span>
                {/if}      
                {if $entry.levelfoot}
                    {if $entry.depth == 1 && $entry.last}
                        </li>
                    {elseif $entry.depth == 0}
                        </li>
                    {/if}
                    </ul>
                    {if $entry.depth == 1}</div></div>{/if}
                {/if}
            {/menu}{/strip}
        </div>
    
    

 

### Nested navigation, 3 levels

- with list  
- check if subnodes exists 

    <ul class="mainNav">
            {list childrenof=root filter="has menu_position main"}
                <li>{link node=$item.node class=",on"}{$title}{/link}
                    {if $item.active}
                        {loadnodes childrenof=$item.node var=subitems honor_show_in_menu=true}
                        {if $subitems|@count}
                            <ul class="subNav">
                                {foreach from=$subitems item=subitem name=subnavig}
                                    <li>{link node=$subitem.node class=",on"}{$subitem.content->title}{/link}
                                        {if $subitem.active}
                                            {loadnodes childrenof=$subitem.node var=subitems honor_show_in_menu=true}
                                            {if $subitems|@count}
                                                <ul>
                                                    {foreach from=$subitems item=subitem name=subsubnavig}
                                                        <li>{link node=$subitem.node class=",on"}{$subitem.content->title}{/link}</li>
                                                    {/foreach}
                                                </ul>
                                            {/if}                         
                                        {/if}
                                    </li>
                                {/foreach}
                            </ul>
                        {/if}
                    {/if}
                </li>
            {/list}
        </ul>
    
    

 

### Language Switch

    <ul class="siteNav">
            {foreach_language node=$node show_single=false}
                <li>
                     <a href="{href node=$entry.node lg=$entry.lg}" {if $entry.lg == $lg}class="on"{/if}>{$entry.lg}</a>
                     {if !$entry.last}|{/if}
                </li>
            {/foreach_language}
        </ul>
    
        <ul class="siteNav">
            {foreach_language node=$node show_single=false}
                <li>
                     <a href="{href node=$entry.node lg=$entry.lg}" {if $entry.lg == $lg}class="on"{/if}>{$entry.lang->name|escape}</a>
                     {if !$entry.last}|{/if}
                </li>
            {/foreach_language}
        </ul>
    



### List parent categories

Sometimes you want to show the parent categories of the active node. And usually you want to show the current categories at a fixed depth. 

To do this the list of parents is loaded into the $parents variable. Here, $parents.0 is the root node, and $parents.1 is the first node from the root towards the current node. This example uses childrenof=$parents.2, which means nodes at level 3 will be listed (root is on level 0). 



    {assign var=parents value=$node->get_parents(true)}
      {if $parents.2}
        <ul>
        {list childrenof=$parents.2}
          <li>{$title|escape}</li>
        {/list}
        </ul>  
      {/if}
    

 

### Include Inactive

    {list include_inactive=true}

 [1]: #nav1
 [2]: #nav2
 [3]: #nav3
 [4]: #nav4
 [5]: #lang