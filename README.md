# ISW Map Compare

Compare two screenshots of the same area from the [Institute for the Study of War’s interactive map](https://storymaps.arcgis.com/stories/36a7f6a6f5a9448496de641cf64bd375). The tool aligns the overlapping area, flags likely changes in shading, and shows paired close-ups.

## Report examples

The five pairs in [examples/155](examples/155) are the original PNG screenshots from [Ukraine Weekly Update #155](https://khorne209.substack.com/p/russia-attempts-large-scale-armored), published December 24, 2026. The screenshot filenames have been shortened. The map imagery and underlying data are excluded from the software license.

The page opens in **Highlight changes**. Switching sectors or choosing your own pair keeps the current display mode. In **Swipe to compare**, drag the divider or use the arrow keys. **Copy comparison link** shares the sector and opens it in the default view. The five examples use saved alignment parameters. Local images stay in your browser.

## Link a future report without editing code

1. Put two PNG files in a new numbered folder under **examples**. For example, use **examples/156/lyman-old.png** and **examples/156/lyman-new.png**. Use lowercase letters, numbers and hyphens for the place name. Only publish images intended for public viewing.
2. Add **#156-lyman** to the hosted page URL. The page loads that pair and calculates its alignment in the reader’s browser. Check that roads and towns stay put when you switch dates.
3. Link the screenshot or a caption in the post to that URL. Use a fresh issue number each week so earlier links keep working. These direct links do not change the five example buttons.

## Use it offline

Download [index.html](https://github.com/AdamColligan/ISW_map_compare/raw/refs/heads/main/index.html) and open it in a browser. No installation or build step is needed. All comparison runs locally. The tool does not upload the images.

1. Choose the earlier and later screenshots. Use the same map style, similar zoom and plenty of overlap. Different crops are fine.
2. Select **Compare**. Hold **Hold for earlier** or **Hold for later** to check that towns and roads stay aligned.
3. Select **Paired close-ups** to inspect individual changes. Try **Fine** for smaller changes or **Large changes** to reduce noise.
4. Select **Save PNG** to export the current view. **Download HTML** saves the tool without your images or results.

On Android, some file viewers cannot open the image picker. Try opening the page in Chrome.

## Reading the results

Each marker shows the dominant earlier → later color transition in the detected patch. The marker color corresponds to the later fill. A change in shading can reflect a revised assessment or a rendering difference. Check the source maps before interpreting it. Thin boundaries, stripes, labels and water can produce false positives or missed changes.

This independent tool is not affiliated with ISW. The [0BSD license](LICENSE) covers the software only. Keep the original map credits when sharing results.
