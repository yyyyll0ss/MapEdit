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

## Santa Clarita · Adding a missing footprint

[![Eight views of the red roof in Santa Clarita. The historical map omits the building. MapEdit outlines it in turquoise, with the white reference outline in the last panel.](assets/santa-clarita.jpg)][santa-clarita]

The historical map leaves the **red roof in the center** unmarked. MapEdit adds the building and captures the narrow notch on the left. The notch tapers to a point in the prediction and has square corners in the ground truth.

[Compare all eight views in Santa Clarita ↗][santa-clarita]

## Austin · Correcting a misplaced footprint

[![Eight views of a brown roof in Austin. The historical footprint misses the upper-left wing. The MapEdit and ground-truth panels show the corrected extent.](assets/austin.jpg)][austin]

The yellow outline sits too far down and to the right, missing the **upper-left wing** of the house. MapEdit recovers that wing, though the small recesses along the lower edge still differ from the reference.

[Compare all eight views in Austin ↗][austin] &nbsp; · &nbsp; [Browse 20 cases, including failures ↗][gallery]

## Explore six cities

The public demo covers **11 local windows** and **21 cross-city tiles**. The edit totals cover the full study areas. Choose **Reset view** or press <kbd>R</kbd> to return to the example after zooming. Use the case gallery to move between locations.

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

The Auckland views combine © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) with imagery from [LINZ / Auckland Council](https://data.linz.govt.nz/layer/121752/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The MC-BU Spatial v1 comparisons use LARIAC7 winter 2023 imagery for Santa Clarita and City of Austin AerialMosaics 2023 for Austin. We cropped the imagery and overlaid building outlines for display. See [data sources and reuse terms](docs/ATTRIBUTION.txt) for all six cities.

[demo]: https://yyyyll0ss.github.io/MapEdit/#case=B&en=1
[auckland]: https://yyyyll0ss.github.io/MapEdit/#case=early&en=1
[revert]: https://yyyyll0ss.github.io/MapEdit/#case=revert&en=1
[christchurch]: https://yyyyll0ss.github.io/MapEdit/#case=C&en=1
[lahaina]: https://yyyyll0ss.github.io/MapEdit/#case=E&en=1
[compare]: https://yyyyll0ss.github.io/MapEdit/#page=cross&en=1
[gallery]: https://yyyyll0ss.github.io/MapEdit/#page=gallery&en=1
[santa-clarita]: https://yyyyll0ss.github.io/MapEdit/#page=cross&en=1&view=%7B%22city%22%3A%22santa_clarita%22%2C%22mode%22%3A%22grid%22%2C%22cam%22%3A%7B%22x%22%3A355944.75%2C%22y%22%3A3814069.75%2C%22z%22%3A1.78%7D%2C%22split%22%3A0.5%2C%22left%22%3A0%2C%22right%22%3A5%2C%22width%22%3A3.75%2C%22inspect%22%3A%7B%22tile%22%3A%22x1158_y12415%22%2C%22layer%22%3A6%2C%22index%22%3A3%7D%7D
[austin]: https://yyyyll0ss.github.io/MapEdit/#page=cross&en=1&view=%7B%22city%22%3A%22austin%22%2C%22mode%22%3A%22grid%22%2C%22cam%22%3A%7B%22x%22%3A603618.0313%2C%22y%22%3A3356045.75%2C%22z%22%3A4.05%7D%2C%22split%22%3A0.5%2C%22left%22%3A0%2C%22right%22%3A5%2C%22width%22%3A3.75%2C%22inspect%22%3A%7B%22tile%22%3A%22x1964_y10924%22%2C%22layer%22%3A6%2C%22index%22%3A0%7D%7D
