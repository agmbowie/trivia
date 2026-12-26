# Kai & Kōrero

*Good food, good talk.* A deck of 240 original conversation questions for families: 40 in each of six topics, every one with a "Dig deeper" follow-up. It is a plain web page; there is nothing to install or build.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `kai-and-korero`.
2. Choose **Add file → Upload files**, then drag in everything from this folder. Keep the `questions` folder as it is.
3. Press **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and press **Save**.
5. Wait a minute or two, then visit `https://YOUR-USERNAME.github.io/kai-and-korero/`.

On a phone, use the browser's **Add to Home Screen** option so that it is handy at the table.

## What is in the folder

| File | What it does |
| --- | --- |
| `index.html` | The app |
| `cards.html` | The whole deck as printable cards, 12 to an A4 page |
| `topics.js` | Topic names and colours |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | The app icon for browser tabs and phone home screens |
| `questions/` | One file of questions for each topic |

## Add or change questions

Open a file in `questions` on GitHub, press the pencil icon and edit. Each question is one line:

```js
{q:"What was the best five minutes of your day?", f:"What would have made it last longer?", k:1},
```

- `q` is the question.
- `f` is the follow-up behind the "Dig deeper" switch.
- `k:1` marks a question that suits younger children. Leave it out if it doesn't.

Keep the comma between lines. If your text needs a double quotation mark, type `\"`. The app counts the questions for you.

## Privacy

Names, favourites and progress are saved only in the browser on each device. They are never sent anywhere. The page loads its two fonts from Google Fonts.
