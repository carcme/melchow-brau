# Melchow Brau

Melchow Brau is a bilingual website for a private brewery north of Berlin.
It presents brewery information, beer products and recipes, upcoming events,
gallery images, and contact details. Visitors can switch between English and
German, browse products by tag, view individual product pages, and use a
Formspree contact form.

## Features

- English and German content with a language toggle
- Brewery overview and featured products
- Product/recipe listings with tags and individual detail pages
- Upcoming events sourced from Contentful
- Image gallery
- Contact form and embedded Google map
- Responsive navigation and site metadata

## Technologies

- [Gatsby 5](https://www.gatsbyjs.com/) static site generator
- [React 18](https://react.dev/) and GraphQL
- [Contentful](https://www.contentful.com/) headless CMS
- [Styled Components](https://styled-components.com/) and CSS
- Gatsby Image, Sharp, and source filesystem plugins
- React Helmet for page metadata
- React Icons and Flag Icons
- [Formspree](https://formspree.io/) contact form handling
- [Netlify](https://www.netlify.com/) deployment
- Google Fonts and the Gatsby WebFonts plugin

## Getting Started

### Prerequisites

- Node.js 18
- npm
- A Contentful access token

### Installation

```bash
git clone https://github.com/carcme/melchow-brau.git
cd melchow-brau
npm install
```

Create an environment file for the Gatsby build environment you are using.
For example, development mode uses `.env.development`:

```dotenv
CONTENTFUL_ACCESS_TOKEN=your_contentful_access_token
```

Start the development server:

```bash
npm start
```

The site is available at <http://localhost:8000>. Gatsby also provides GraphQL
at <http://localhost:8000/___graphql>.

## Available Scripts

```bash
npm start       # Start the Gatsby development server
npm run develop # Start the Gatsby development server
npm run build   # Create a production build
npm run serve   # Serve the production build locally
npm run clean   # Clear Gatsby caches and generated files
```
