# ISW Map Compare

Compare two screenshots of the same area from the [Institute for the Study of War’s interactive map](https://storymaps.arcgis.com/stories/36a7f6a6f5a9448496de641cf64bd375). The tool aligns the overlapping area, flags likely changes in shading, and shows paired close-ups.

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
