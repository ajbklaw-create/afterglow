# Afterglow

Generate a mountain sunset and save it as a 2400 × 1500 wallpaper.

Download **index.html** and open it in a browser. Choose **New landscape** to move the sun and reshape six overlapping ridgelines. Switch between Apricot, Glacier and Orchid to recolor the same scene, then choose **Save PNG**.

The print number is the seed. Add it to the address as a fragment, like `index.html#71208`, to revisit a landscape. Select the same palette to match the original colors.

## How it works

A seeded random sequence sets the phases of eight sine waves per ridge. The lake samples horizontal strips of the finished sky and mountains, shifting them farther sideways toward the foreground.

Everything runs locally with the Canvas API. No packages, accounts or network requests are needed.
