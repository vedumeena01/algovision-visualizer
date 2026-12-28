<div align="center">

<a href="#run-it"><picture><source media="(max-width: 640px)" srcset=".github/assets/banner-mobile.svg"><img src=".github/assets/banner.svg" width="100%" alt="AlgoVision: watch sorting algorithms work, one comparison and swap at a time"></picture></a>

<a href="#run-it"><img src=".github/assets/btn-run.svg" width="160" alt="Run it"></a>
<a href="#compare-the-algorithms"><img src=".github/assets/btn-compare.svg" width="160" alt="Compare sorts"></a>

Pick an algorithm, press sort and watch every step.<br>
One HTML file, with nothing to install or build.

<img src="https://img.shields.io/badge/JavaScript-161F2D?style=flat-square&logo=javascript&logoColor=DCE9F7" height="24" alt="JavaScript"> <img src="https://img.shields.io/badge/HTML-161F2D?style=flat-square&logo=html5&logoColor=DCE9F7" height="24" alt="HTML"> <img src="https://img.shields.io/badge/Tailwind%20CSS-161F2D?style=flat-square&logo=tailwindcss&logoColor=DCE9F7" height="24" alt="Tailwind CSS">

</div>

<div align="center">

<img src=".github/assets/demo.webp" width="880" alt="Bars being sorted step by step while the comparison and swap counters rise">

</div>

## Run it

Open `index.html` in a browser, or start a local server:

```bash
git clone https://github.com/vedumeena01/algovision-visualizer.git
cd algovision-visualizer
python -m http.server 3000
```

Then open http://localhost:3000. The page loads Tailwind CSS from a CDN, so the first visit needs an internet connection.

## What you can change

- **Algorithm:** bubble, insertion, selection or quick sort
- **Array size:** 15 to 65 bars
- **Speed:** slow enough to follow each step, or fast enough to see the pattern

Two counters show the comparisons and swaps so far. Indigo bars are waiting, rose bars are being compared, and green bars are in their final place.

## Compare the algorithms

| Algorithm | Best | Average | Worst | Extra memory | Stable |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Bubble sort | O(n²) here | O(n²) | O(n²) | O(1) | Yes |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |

Try this: run bubble sort and quick sort at the same size and compare the counters.

## Ideas for later

- Merge sort and heap sort
- Graph algorithms such as BFS, DFS and Dijkstra

## License

Released under the [MIT License](LICENSE).

<div align="center">

<a href="https://github.com/vedumeena01"><img src=".github/assets/footer.svg" width="100%" alt="More projects by Vedprakash Meena"></a>

Built by [Vedprakash Meena](https://github.com/vedumeena01) &nbsp;·&nbsp; [Portfolio](https://vedumeena01.github.io) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/vedprakash-meena-58a427309)

</div>
