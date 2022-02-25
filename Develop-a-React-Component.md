>In this Wiki, I would like to document how I create this React component and publish it.


1. Prerequisites

   1. Install required libraries

   ```bash
   npm install react react-dom

   npm install yarn
   ```

   2. Register a free account in [npm, Inc.](https://www.npmjs.com/)

1. Use the create-react-library to create a template

   ```bash
   npm install -g create-react-library && create-react-library
   ```

   Answer to questions:

   **Package Name** reactjs-rating-component

   **Package Description** A rating component using React.js

   **Author's GitHub Handle** adafycheng

   **GitHub Repo Path** adafycheng/reactjs-rating-component

   **License** MIT

   **Package Manager** yarn

   **Template** default

   In one terminal,

   ```bash
   cd reactjs-rating-component && yarn start
   ```

   In another terminal,

   ```bash
   cd reactjs-rating-component/example && yarn start
   ```

1. Modify src/index.js

   ```jsx
   import React from 'react';

   const containerStyle = {
       padding: '1em',
       display: 'flex',
       flexWrap: 'wrap'
   }

   const ratingStyle = {
       width: '150px'
   }

   let headingStyle = {
       fontSize: '1.5em',
       fontWeight: 'bold',
       width: '250px'
   }

   let subheadingStyle = {
       width: '250px'
   }

   let starStyle = {
       fontSize: '1.5em',
       rowSpan: '2'
   }

   const RatingComponent = ({ heading, subheading, rate, headingColor='black', subheadingColor='grey', starColor='red' }) => {
       const final = [];
       headingStyle = {...headingStyle, color: headingColor};
       subheadingStyle = {...subheadingStyle, color: subheadingColor};
       starStyle = {...starStyle, color: starColor};

       for (var i=1; i<=5; i++) {
           if (rate >=i) {
               final.push(<span style={starStyle}>&#9733;</span>);
           } else {
               final.push(<span style={starStyle}>&#9734;</span>);
           }
       }

       return (
           <div style={containerStyle}>
               <span>
                 <div style={headingStyle}>{heading}</div>
                 <div style={subheadingStyle}>{subheading}</div>
               </span>
               <span style={ratingStyle}>
                {final}
               </span>
           </div>
       )
   }

   export default RatingComponent
   ```

1. Modify example/src/App.js for testing

   ```jsx
   import React from 'react'

   import RatingComponent from 'reactjs-rating-component'
   import 'reactjs-rating-component/dist/index.css'


   const App = () => {
     return <>
       <RatingComponent heading="C#" subheading="6 months" rate="2" starColor="purple" />
       <RatingComponent heading="Java" subheading="11 years" rate="4" />
       <RatingComponent heading="JavaScript" subheading="10 years" rate="4" headingColor='purple' subheadingColor='orange' starColor="green" />
       <RatingComponent heading="Node.js" subheading="6 months" rate="3" starColor="purple" />
       <RatingComponent heading="React" subheading="6 months" rate="2" starColor="purple" />
     </>
   }

   export default App
   ```

   View the demo at http://localhost:3000/.

1. Update package.json for versions.

   ```json
   {
     "name": "reactjs-rating-component",
     "version": "1.0.4",
     "description": "A rating component built using React.js",
     "author": "adafycheng",
     "license": "MIT",
     "repository": "adafycheng/reactjs-rating-component",
     "main": "dist/index.js",
     "module": "dist/index.modern.js",
     "source": "src/index.js",
     ...
   }
   ```

1. Build the component.

   ```bash
   npm run build
   ```

1. Publish the component.

   ```bash
   npm login
   npm publish
   ```

## References
1. **React** [Using HTTPS in Development](https://create-react-app.dev/docs/using-https-in-development)

