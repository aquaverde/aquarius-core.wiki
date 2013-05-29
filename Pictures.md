[Pictures Loop][1]  
[Resize & Crop pictures][2]  
[Random pictures][3]  
[Shuffle background pictures (getfield example)][4]  
 

### Pictures Loop

    <ul class="gallery">
            {foreach from=$pictures item=picture}
                <li class="{cycle values=',,last'}>
                    <a href="{$picture.file}" rel="group1" title="{$picture.legend}">
                        <img src="{$picture.file|th}" alt="{$picture.legend}" />
                    </a>
                </li>
            {/foreach}
        </ul>
    

 

### Resize & Crop pictures

To use resized images, there are three smarty function available. The two modifiers `th` and `alt` are shortcuts to use preset picture sizes. The `resize` function has more options. 

Examples using the thumbnail or alternative size of a picture: 

    <img src="{$picture.file}" alt="This is the normal size" />
       <img src="{$picture.file|th}" alt="This is the thumbnail version" />
       <img src="{$picture.file|alt}" alt="This is the alternative size" />
    

What sizes the generated thumbnails and alternative versions will be depends on the directory settings. 

Using `resize` 

    <img src="{resize image=$picture.file}" alt="Using standard settings" />
       <img src="{resize image=$picture.file w=200}" alt="Resized to a maximum width of 200px" />
       <img src="{resize image=$picture.file h=120}" alt="Resized to a maximum height of 120px" />
       <img src="{resize image=$picture.file width=300 height=300}" alt="Resized 300px on each side, longer side will be cropped" />
       <img src="{resize image=$picture.file crop_ratio=1:2}" alt="Center-cropped so that picture is twice as tall as it is wide" />
       <img src="{resize image=$picture.file c=5:1 h=50}" alt="Center-cropped so that width is 5 times the height and then resized to a maximum height of 50px" />
       <img src="{resize image=$picture.file q=60}" alt="Adjusted JPEG-quality to 60%" />
    

 

### Display a random picture out of a list of pictures.

The option `inherit` causes the function to search the 'pictures' fields of the parents should the current content not have any. 

    {dynamic}
            {getfield field=pictures inherit=true pick=random var=background_picture}
            <img src="{$background_picture.file|escape}" alt="{$background_picture.legend|escape}" />
        {/dynamic}
    

 

### Shuffle background pictures

This example assumes that the content form has a multi-file field called 'background_pictures'. 



    {getfield field=background_pictures shuffle=true var=background_pictures}                
        <ul class="fadeBkg">
            {foreach from=$background_pictures item=background_picture}
                <li><img src="{$background_picture.file}" alt="{$background_picture.legend|escape}" title="{$background_picture.legend|escape}" /></li>
            {/foreach}
        </ul>

 [1]: #loop
 [2]: #resize
 [3]: #randompictures
 [4]: #background