In this Wiki, I would like to document how I create this React component and publish it.

# Development

1. Prerequisites

   ```bash
   npm install react react-dom

   npm install jquery

   npm install -g serve

   npm install yarn
   ```

2. Use the create-react-library to create a template

   ```bash
   npm install -g create-react-library && create-react-library
   ```

   In one terminal,

   ```bash
   cd reactjs-rating-component && yarn start
   ```

   In another terminal,

   ```bash
   cd reactjs-rating-component && yarn start
   ```

3. Modify 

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

3. Build application.

   `npm run build`

   `serve -s build`

4. Run application.

   `cd myfirstreac`

   `npm start`

   `HTTPS=true npm start`


## References
1. **React** [Using HTTPS in Development](https://create-react-app.dev/docs/using-https-in-development)

