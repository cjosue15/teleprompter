# Teleprompter App# Astro Starter Kit: Minimal

A professional teleprompter application built with Astro, featuring mirror mode, customizable settings, and smooth text scrolling.```sh

npm create astro@latest -- --template minimal

## ✨ Features```

- **Mirror Mode**: Flip text horizontally for teleprompter reading> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

- **Black Background**: Professional reading mode with black background

- **Customizable Settings**:## 🚀 Project Structure

  - Adjustable font size (16px - 72px)

  - Variable scroll speed (1-10)Inside of your Astro project, you'll see the following folders and files:

  - Auto-scroll toggle

  - Mirror mode toggle```text

- **Keyboard Controls**:/

  - `Space`: Play/Pause scrolling├── public/

  - `Escape`: Return to settings├── src/

  - `R`: Reset scroll position│ └── pages/

  - `↑/↓`: Manual scroll control│ └── index.astro

- **Responsive Design**: Works on desktop and mobile devices└── package.json

````

## 🚀 Getting Started

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

### Prerequisites

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

- Node.js (version 18 or higher)

- pnpm (recommended) or npmAny static assets, like images, can be placed in the `public/` directory.



### Installation## 🧞 Commands



1. Clone the repositoryAll commands are run from the root of the project, from a terminal:

2. Install dependencies:

```sh| Command                   | Action                                           |

pnpm install| :------------------------ | :----------------------------------------------- |

```| `npm install`             | Installs dependencies                            |

| `npm run dev`             | Starts local dev server at `localhost:4321`      |

3. Start the development server:| `npm run build`           | Build your production site to `./dist/`          |

```sh| `npm run preview`         | Preview your build locally, before deploying     |

pnpm run dev| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |

```| `npm run astro -- --help` | Get help using the Astro CLI                     |



4. Open your browser and navigate to `http://localhost:4321`## 👀 Want to learn more?



## 🎯 UsageFeel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).


1. **Configure Settings**:
   - Enter your script text in the textarea
   - Adjust font size and scroll speed using the sliders
   - Enable mirror mode if needed for teleprompter reading
   - Enable auto-scroll for automatic text scrolling

2. **Start Reading**:
   - Click "Start Reading" to enter reading mode
   - The screen will turn black with your text displayed
   - Use keyboard shortcuts for control during reading

3. **Reading Controls**:
   - Click the play/pause button or press Space to control scrolling
   - Click the settings button or press Escape to return to configuration
   - Use arrow keys for manual scroll control

## 🛠 Development

### Available Scripts

- `pnpm run dev` - Start development server
- `pnpm run build` - Build for production
- `pnpm run preview` - Preview production build locally

### Project Structure

```text
/
├── public/
│   └── favicon.svg
├── src/
│   └── pages/
│       └── index.astro     # Main teleprompter application
├── .github/
│   └── copilot-instructions.md
├── astro.config.mjs
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
````

## 🎨 Customization

The teleprompter app is built as a single Astro page with inline styles and JavaScript. You can customize:

- **Styling**: Modify the CSS in `src/pages/index.astro`
- **Functionality**: Update the JavaScript class in the same file
- **Settings**: Adjust default values in the TeleprompterApp constructor

## 📱 Responsive Design

The app automatically adapts to different screen sizes:

- Desktop: Full-screen reading experience
- Mobile: Optimized touch controls and responsive layout

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
