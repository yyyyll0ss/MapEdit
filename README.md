<p align="center">
  <a href="https://yyyyll0ss.github.io/MapEdit/#case=B&amp;en=1">
    <img src="assets/mapedit.webp" width="100%" alt="MapEdit — Human-inspired Agentic Map Editing for Reliable Building Footprint Updating. A swipe across Auckland compares historical and updated footprints.">
  </a>
</p>

<p align="center">
  <strong><a href="https://yyyyll0ss.github.io/MapEdit/#case=B&amp;en=1">Open interactive demo ↗</a></strong>
  &nbsp; · &nbsp; <a href="https://yyyyll0ss.github.io/MapEdit/#page=gallery&amp;en=1">Case gallery</a>
  &nbsp; · &nbsp; <a href="#run-locally">Run locally</a>
  &nbsp; · &nbsp; <a href="docs/ATTRIBUTION.txt">Data credits</a>
</p>

**MapEdit** is an agent that updates building footprints using historical vector maps and recent imagery. A footprint can have the right shape in the wrong place. Moving it preserves details that redrawing it might erase.

- **Inspect** · The agent compares the imagery with the map to decide whether a footprint needs an edit.
- **Revise** · It can move, replace, add or remove a footprint. It saves each version for review.
- **Verify** · It checks the result against the imagery and can keep any saved version, including the original.

## Auckland · Which edit did MapEdit keep?

[![Three states of one Auckland roof. The agent selected the blue translated footprint in the middle, keeping the step on the right edge.](assets/auckland.jpg)][auckland]

Look at the small step on the **right edge** of the roof. Moving the yellow outline from **M0** to **M1** keeps that detail. The replacement in **M2** cuts across it. MapEdit chose **M1** for the final map.

[Replay this edit ↗][auckland] &nbsp; · &nbsp; [See a reversal ↗][revert]

## Austin · A missing footprint by the water

[![Eight views of a waterfront roof in Austin. The historical map has no outline here. MapEdit traces the roof in turquoise, and the last panel shows the ground truth in white.](assets/austin.jpg)][austin]

The long roof beside the water is visible in the imagery but missing from the historical map. MapEdit recovers the footprint. Compare the angled ends of its outline with the white ground truth in the last panel.

[Explore all eight views ↗][austin] &nbsp; · &nbsp; [Browse 20 cases, including failures ↗][gallery]

## Explore six cities

[**Map edits**][demo] &nbsp; · &nbsp; [Auckland][demo] · [Christchurch][christchurch] · [Lahaina][lahaina]

Drag the divider to inspect a move, an addition or a removal. Hold <kbd>Space</kbd> to see the imagery alone.

[**Method comparison**][compare] &nbsp; · &nbsp; Austin · Santa Clarita · Holly Springs

Choose **Expand all** to zoom across the same roofs in eight panels. Hold <kbd>G</kbd> to see ground truth.

## Run locally

The explorer replays saved results in your browser. It requires no model weights or GPU and makes no changes to OpenStreetMap. To start it with Python 3, run the following from the repository root.

```bash
python -m http.server 8767 --bind 127.0.0.1 --directory docs
```

Open `http://127.0.0.1:8767/#en=1` in a browser. Use the language switch for Chinese.

### Imagery and map credits

The Auckland views combine © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) with imagery from [LINZ / Auckland Council](https://data.linz.govt.nz/layer/121752/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Austin comparison uses City of Austin imagery from MC-BU Spatial v1. We cropped the imagery and overlaid building outlines for display. See [data sources and reuse terms](docs/ATTRIBUTION.txt) for all six cities.

[demo]: https://yyyyll0ss.github.io/MapEdit/#case=B&en=1
[auckland]: https://yyyyll0ss.github.io/MapEdit/#case=early&en=1
[revert]: https://yyyyll0ss.github.io/MapEdit/#case=revert&en=1
[christchurch]: https://yyyyll0ss.github.io/MapEdit/#case=C&en=1
[lahaina]: https://yyyyll0ss.github.io/MapEdit/#case=E&en=1
[compare]: https://yyyyll0ss.github.io/MapEdit/#page=cross&en=1
[gallery]: https://yyyyll0ss.github.io/MapEdit/#page=gallery&en=1
[austin]: https://yyyyll0ss.github.io/MapEdit/#page=cross&en=1&view=%7B%22city%22%3A%22austin%22%2C%22mode%22%3A%22grid%22%2C%22cam%22%3A%7B%22x%22%3A603203.125%2C%22y%22%3A3355515.25%2C%22z%22%3A4.45%7D%2C%22split%22%3A0.5%2C%22left%22%3A4%2C%22right%22%3A5%2C%22gt%22%3Afalse%2C%22width%22%3A4%2C%22choice%22%3A%22x5%22%2C%22inspect%22%3A%7B%22tile%22%3A%22x1963_y10922%22%2C%22layer%22%3A6%2C%22index%22%3A1%7D%7D
