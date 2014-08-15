# getPageAssets

This snippet iterates over any assets assigned to the given page (defaults to the current page).  It is similar to getResources, except instead of getting resources, it is retrieving assets; the filter parameters therefore apply to the asset parameters and not to page properties.

## Parameters

The **getPageAssets** Snippet accepts the following arguments:

* `&page_id` (integer) Page id of the page whose assets/images you want to see. Defaults to the current page.
* `&outerTpl` (string) formats the Outer Wrapper of List (Optional). This can be an inline formatting string or the name of a MODX Chunk.
* `&innerTpl` (string) formats the Inner Item of List. This can be an inline formatting string or the name of a MODX Chunk (Warning: output filters may require use of a real chunk instead of a formatting chunk).
* `&firstTpl` (string) formats the first item of List. This can be an inline formatting string or the name of a MODX Chunk (Warning: output filters may require use of a real chunk instead of a formatting chunk).
* `&lastTpl` (string) formats the last Item of List. This can be an inline formatting string or the name of a MODX Chunk (Warning: output filters may require use of a real chunk instead of a formatting chunk).
* `&onOne` (string) name of chunk (innerTpl, firstTpl, lastTpl) to use when there is only 1 result (this is rare).
* `&is_active` (boolean) Get all active records only. Default: 1.  
* `&is_image` (boolean) if true, return only images, if false, only other assets. If not set, we get everything. Default will return *all* assets.
* `&group` (string) if supplied, this will filter results to those in the specified group.
* `&limit` (integer) Limit the records to be shown (if set to 0, all records will be pulled)
* `&sort` (string) which column we should sort the results by (usually requires a "Product." prefix).  Default: `Product.seq` -- this will return the assets in the same order you arranged them in the manager.  You can specify a random sort order using `RAND()`
* `&dir` (string) which direction should the results be sorted?  `ASC` or `DESC`.  Optional.

## Examples

The innerTpl and outerTpl arguments can accept in-line formatting strings or the names of MODX Chunks, but WARNING: the output filters do not work when using a formatting string (sorry, I really tried to make them work).  Instead, create a standard chunk and reference it.

    [[getPageAssets? 
        &innerTpl=`myInnerTpl`
        &is_image=`1`
    ]]

Where **myInnerTpl** is

    <img 
        src="[[+asset_id:resize=`300x500`]]" 
        width="300" height="500" alt="[[+Asset.alt]]" />

Often, you will want to restrict your results to images by using the `&is_image` option.


The **outerTpl** should use the `[[+content]]` placeholder to indicate where the sum of the innerTpl's will be placed.

    [[getPageAssets? 
        &innerTpl=`myInnerTpl`
        &outerTpl=`<div class="myclass">[[+content]]</div>`
    ]]

For more customizations, you can specify either the `&firstTpl` or `&lastTpl`, or both.

    [[getPageAssets? 
        &firstTpl=`myFirstTpl`
        &innerTpl=`myInnerTpl`
        &is_image=`1`
    ]]



## No Results

Instead of using yet-another-MODX chunk to display a message when no assets are found, you should instead use a MODX "empty" filter to accomplish this:

    [[getPageAssets:empty=`No images found`? &innerTpl=`myAssetChunk`]]


## Placeholders

Most of the placeholders here should include "Asset." as a prefix.

* `[[+asset_id]]`
* `[[+group]]`
* `[[+Asset.url]]`
* `[[+Asset.thumbnail_url]]`
* `[[+Asset.width]]`
* `[[+Asset.height]]`
* `[[+Asset.alt]]`


## Changing the Output Size

The getPageAssets Snippet does not force changes to image sizes directly, instead you can use the [[resize]], [[scale2h]], or [[scale2w]] output filters to display different sizes. 

E.g. consider the Chunk **myInnerTpl**:

    <li>
        <img src="[[+asset_id:resize=`300x500`]]" 
            width="300" height="500" 
            alt="[[+Asset.alt]]" />
    </li>


Called by :

    [[getPageAssets? 
        &innerTpl=`myInnerTpl`
    ]]

