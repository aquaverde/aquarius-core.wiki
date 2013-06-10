[Pointing to active node][1]  


### Get pointings to active node

    {pointings to=$node limit=1 shuffle=true children_of=50}
            <p>{link node=$pointing}{$pointing->title}{/link}</p>
    {/pointings}
    



### Get pointings to active node, example with pictures

    <ul id="slide-images">
            {pointings to=$node shuffle=true children_of=50}
            <li>
                <img src="{$pointing->picture.file}" alt="{$pointing->picture.legend}" />
            </li>
            {/pointings}
        </ul>



### Pointing Legend

    {foreach from=$pointing_legend item=pointing}
        {link node=$pointing.node}{$pointing.legend}{/link}
    {/foreach}    
