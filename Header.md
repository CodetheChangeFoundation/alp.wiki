### props
* **page** 'location' | 'volunteerLogin' | 'signUp' | 'checkIn' | 'adminLogin' | 
             
These values are pre-defined and their corresponding values are stored in /src/constants.jsx.
             If the page doesn't have a specific props.page(i.e admin views shift data, volunteer data, locations 
             page), leave props.page unassigned.
Usage:

    import Head from './components/header/header.jsx
    import constants from './constants.jsx

    const subText = constants.headerConstants.subText

    function YourComponent(){
      return(
        <div>
          <Head page={subText.location}/>
        </div>
      );
    }
