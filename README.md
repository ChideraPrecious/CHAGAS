# Chagas Explorer

## Run the app

Extract the ZIP and open `index.html` in a modern browser. All code, illustrations, typefaces and the 3D renderer are embedded. The app works offline. The links in Sources open the published references online.

## Present the journey

1. Choose **1, 3, 6 or 9** from **Bugs** in the Journey view. Six is the default. The group scenes use that count, while the close-up follows one bug. The count is illustrative and does not change the model.
2. Press Play to watch the one-minute journey. Drag the slider or select a stage to review a particular event. Use **Inspect bug in 3D** to rotate and enlarge the insect.
3. Select **Spray control** to watch the last 15 seconds. Switch between **With spraying** and **No spraying**. The shield represents temporary protection. Its disappearance shows how a treated house becomes susceptible again.
4. Select **Compare in model**. The solid curves use your selected rates. The dashed curves show the same model with both spraying rates set to zero. The graph also offers a comparison with no forest migration. Move over the graph or use its arrow keys to see the estimates at a selected time.
5. Select **2D pathway** for the illustrated route and a separate control panel. Select any panel to open the corresponding scene.
6. Choose **Export** to save the current scene, full pathway or model graph as a PNG. The CSV includes the chosen parameters and, if enabled, the comparison curves.

## Put the app on GitHub Pages

1. Use a repository intended for this project. Commit the extracted `index.html` to the root of the publishing branch, typically `main`. Only this file is needed.
2. Open the repository's **Settings** and select **Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose the branch containing the file, select **/(root)** and save. When the deployment is ready, open the site link in Pages. Publishing on GitHub Pages normally makes the site publicly accessible.

[GitHub Pages setup instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Explain the science

The forest-to-house scene illustrates the process represented by cS. Infestation from other houses contributes βIS. The paper counts a house in I once a viable colony is present. Treatment moves houses to R, and loss of protection returns them to S.

The feeding and parasite scenes illustrate a separate biological process. An infected triatomine can deposit feces containing *Trypanosoma cruzi* near a bite. Rubbing contaminated material into broken skin can allow entry. The journey illustrates a possibility. The paper's equations do not predict infection in an individual.

The simulation uses the rates from Table 1 and starts with S = 45, I = 5 and R = 0. The default fractional order is 0.90. At model time 20, the default solution gives approximately 5.31 susceptible, 8.29 infested and 36.40 treated houses. Fractional values arise because the model represents continuous quantities. The animation clock, distances and magnifications are illustrative.

The targeted spraying rate r applies to infested houses. General spraying at rate rₒ also affects susceptible houses. The terms (r + rₒ)I and rₒS describe the movement into the treated group. The term wR represents loss of protection. Setting r and rₒ to zero removes both treatment flows. Under this comparison, with all other settings unchanged, the model estimates 49.96 infested houses at t = 20. These are mathematical scenarios. The model does not measure real-world insecticide effectiveness or specify a dose or schedule.

## Sources

- Iyiola, Olaniyi, Bismark Oduro and Lanre Akinyemi. [Analysis and solutions of generalized Chagas vectors re-infestation model of fractional order type](https://doi.org/10.1016/j.chaos.2021.110797). *Chaos, Solitons & Fractals*, vol. 145, 2021, article 110797. See Figure 2, equations (4)–(7) and Table 1.
- Centers for Disease Control and Prevention. [How Chagas Disease Spreads](https://www.cdc.gov/chagas/spreads/index.html).
- World Health Organization. [Chagas disease questions and answers](https://www.who.int/news-room/questions-and-answers/item/chagas-disease).
- World Health Organization. [Chagas disease prevention and control](https://www.who.int/news-room/fact-sheets/detail/chagas-disease-(american-trypanosomiasis)).

The forest, bedroom and professional treatment scenes use AI-generated illustrations. The animated insect and skin cross-section are schematic. Third-party licenses for Three.js, Manrope and Source Serif 4 are included in the HTML.
