[Links loop][1]  
[Link to sibling (prev or next)][2]  
 

### Links Loop

    {if $links|@count}
            <div class="content-links">
                <h4>{wording Links}</h4>
                <ul class="links">
                    {foreach from=$links item=link}
                        <li>
                            <a href="{$link.link|cleanlink}" target="{$link.target}">{$link.text}</a>
                        </li>
                    {/foreach}                
                </ul>
            </div>
        {/if}  
    

 

### Link to sibling (prev or next node)

    <div class="controller">
            {assign var=previous_sibling value=$node|previous_sibling}
            {assign var=next_sibling value=$node|next_sibling}
            {link node=$previous_sibling class="skipPrev"}{wording prev}{/link}
            {if $previous_sibling && $next_sibling}<div class="sep">|</div>{/if}
            {link node=$next_sibling class="skipNext"}{wording next}{/link}
        </div>

 [1]: #linksloop
 [2]: #linksiblings