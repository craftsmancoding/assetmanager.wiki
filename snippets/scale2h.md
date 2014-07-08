# scale2h

The "scale2h" Snippet is an output filter that operates on an asset ID and returns a URL to the image of the desired dimensions.  It scales the asset to a desired height and calculates the width to preserve the aspect ratio of the original image.  This request will trigger the desired image size to be generated if it does not exist already.

## Arguments

Specify the desired height as an integer (in pixels).


## Example

Normally, the asset_id parameter would be supplied via the [[getPageAssets]] Snippet, so the following might be used inside a formatting Chunk where "asset_id" was available as a placeholder:


    [[getPageAssets? 
        &innerTpl=`<img src="[[+asset_id:scale2h=`300`]]" width="[[+asset_id.width]]" height="300" />`
    ]]


The calculated width is available as a placeholder: `[[+asset_id.width]]`


Although unconventional, it is possible to call the scale2h Snippet as a stand-alone Snippet and not as an output filter.  This is useful if you wanted to display a single asset at a desired size.  In the example below, asset ID 123 will be resized to a height of 400.

    <img src="[[scale2h? &input=`123` &options=`400`]]" width="[[+asset_id.width]]" height="400" />
    
Note that this usage would be equivalent to using the [[Asset]] Snippet:

    [[Asset? 
        &asset_id=`123`
        &height=`400` 
        &tpl=`<img src="[[+url]]" width="[[+asset_id.width]]" height="400" />`
    ]]