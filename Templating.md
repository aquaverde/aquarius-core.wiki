Templating with Smarty

## Code snippets
* [Navigation](Navigation)   
* [Pictures](Pictures)  
* [Links](Links)  
* [Pointings](Pointings)  

### On This Page
[Set home ID](/aquaverde/aquarius-core/wiki/Templating#set-home-id)  
[Files loop](/aquaverde/aquarius-core/wiki/Templating#files-loop-)  
[Get parent](/aquaverde/aquarius-core/wiki/Templating#get-parent)  
[Get level](/aquaverde/aquarius-core/wiki/Templating#get-level-of-current-node)  
[Filter](/aquaverde/aquarius-core/wiki/Templating#filter)  
[Get nodes by filter](/aquaverde/aquarius-core/wiki/Templating#get-nodes-by-filter)  
[Video](/aquaverde/aquarius-core/wiki/Templating#video)  
[Youtube](/aquaverde/aquarius-core/wiki/Templating#youtube)  
[Pushed](/aquaverde/aquarius-core/wiki/Templating-Code-snippets#pushed)  
[Footer](/aquaverde/aquarius-core/wiki/Templating#footer)  
[Searchform](/aquaverde/aquarius-core/wiki/Templating#searchform)  
[Hide empty lists](/aquaverde/aquarius-core/wiki/Templating#hide-empty-lists)  
[Load google analytics with ajax](/aquaverde/aquarius-core/wiki/Templating#load-google-analytics-with-ajax-)  
[Smarty Stuff](/aquaverde/aquarius-core/wiki/Templating#smarty-stuff) 

***

 

### Set home ID

    <body{if $node->name==home} id="home"{/if}>
    

 

### Files Loop <a id="filesloop"></a>

    {if $files|@count}
            <div class="content-download">
                <h3>{wording download}</h3>
                <ul class="download">
                    {foreach from=$files item=file}
                        <li><a href="{$file.file}" title="{$file.file|filetype}, {$file.file|size}" target="_blank">
                                {if $file.legend}{$file.legend}{else}{$file.file|basename}{/if}
                            </a>
                            | {$file.file|filetype}, {$file.file|size}
                        </li>
                    {/foreach}                
                </ul>
            </div>
        {/if}  
    

 

### Get parent

    {assign var=parent value=$node->get_parent()}
        <h1>{$parent->title}</h1>
    

 

### Get level of current node

    {* get the node on level 1 *}
    	{assign var="parents" value=$node->get_parents(true)}
    	{assign var="secondlevel" value=$parents.1}
    	{if $secondlevel}<h2>{$secondlevel->get_title()}</h2>{/if}
    

 

### Filter

    {list childrenof=root filter="has menu_position main"}
            <li>{link node=$item.node class=,on}{$title|escape}{/link}
        {/list}
    

 

### Get nodes by filter

    {select filter="has menu_position top"}
            <li>{link node=$item.node class=",on"}{$item.content->title}{/link}</li>
        {/select}
    

 

### Video

    <video autobuffer="autobuffer" controls="controls" width="{$video_width|default:854}" height="{$video_height|default:480}">
            {if $mp4}<source src="{$mp4.file}" type="video/mp4;">{/if}
            {if $ogg}<source src="{$ogg.file}" type="video/ogg;">{/if}
            {if $flv}
            <embed 
                src="/lib/flash/player.swf" 
                width="{$video_width|default:854}" 
                height="{$video_height|default:480}"
                allowscriptaccess="always"
                allowfullscreen="true"
                flashvars="file={$flv.file}&usefullscreen=true&autostart=true&controlbar.position=over" 
                wmode="transparent"
            />
            {/if}
        </video>
    

 

### Youtube

    {if $video_youtube}
            <a href="http://www.youtube.com/embed/{$video_youtube}" class="video cbox" title="" data-width="853" data-height="480">
                <div><span></span></div>
                <img src="http://img.youtube.com/vi/{$video_youtube}/0.jpg" alt="teaser" width="225">
            </a>
        {/if}
    

 

### Pushed

List pushed childs of some node. 

    {pushed childsof=videos shuffle=true limit=1}
            {$entry->code}
        {/pushed
    

 

### Footer

    {load node=root var=root}
        <div id="footer">
            <div class="left">
                <h3>{$root->footer_title}</h3>
                {$root->footer_address}
            </div>
            <div class="right">
                <ul class="footerNav">
                    {list nodes=references,impressum}
                        <li>{link node=$item.node class=",on"}{$title}{/link}</li>
                    {/list}
                </ul>
                <div id="social">
                    {foreach from=$root->footer_social item=social}
                        <a href="{$social.legend}{href node=$node}" target="_blank"><img src="{$social.file}" alt="" /></a>
                    {/foreach}
                </div>
            </div>
        </div>
    

 

### Searchform

    <form action="{href node=search}" method="get" name="searchform">
            <input type="text" name="search" placeholder="{wording keyword search}" class="search" /><input type="submit" value="" class="button" />
        </form>
    

 

### Hide empty lists

    {loadnodes childrenof=241 limit=4 var=news}
        {if $news}
    	<div id="footer">
                <strong>{wording footer_news}</strong>&nbsp; 
    	    {foreach from=$news item=item}
    		{if $item.content->pointer}
    	            | {link node=$item.content->pointer}{$item.content->title}{/link} 
        	        {else}
    	  	    |{$item.content->title}
    		{/if}
    	    {/foreach}
    	</div>
        {/if}
    

 

### Load google analytics with ajax <a id="ajax"></a>

    {if $root->googleanalytics}
        {literal}
            <script>
                $(window).load(function() {
                    var gaJsHost = (("https:" == document.location.protocol) ? "https://ssl." : "http://www.");
                    $.ajax({
                        url: gaJsHost+'google-analytics.com/ga.js', type: 'get', dataType: 'script', cache: true,
                        success: function() { try { _gat._getTracker("{/literal}{$root->googleanalytics}{literal}")._trackPageview(); } catch(err) {} }
                    });
                });
            </script>
        {/literal}
    {/if}

# Smarty stuff

### Using php defines in smarty templates

use $smarty.const.THE\_CONST\_VAR 



### Write { or }

    {ldelim} {rdelim} 



### List formfields from a form

    {$content->get\_fields()|@array\_keys|@print_r}
