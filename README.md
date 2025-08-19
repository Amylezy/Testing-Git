# Testing-Git
<!DOCTYPE html>
<html>
    <head>
        <!--This is your page title that appears on browser window or tab-->
        <title>Unit Conversion</title>
    </head>
    <body>
        <section id="Home">
            <!--This is the main heading-->
            <header><br>Unit Conversions</br></header>
        </section>
        <nav>
          <!--This will be the main unit conversion button -->
        </nav>
        <nav>
            <!--Button for redirecting user to the temperature section-->
            <a href="#temperature"><button>Temperature</button></a>
            <!--Button for redirecting user to the weight section-->
            <a href="#weight"><button>Weight</button></a>
            <!--Button for redirecting user to the distance section-->
            <a href="distance"><button>Distance</button></a>
        </nav>
        <!--Code that was previously added in the preceeding steps-->
        <div id="all-conversion-section">
        <!--This will be the conversion sections for Temperature, Weight and Distance-->
        </div>
        <div id="tmp">
            <firgure>
                <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/thermo.png" width="200px"/>
                <figcapture>Celsius to Fahrenheit Conversion</figcapture>
            </firgure>
            <article>
                <fieldset>
                    <legend>Temperature</legend>
                    <!--The fields and button for Temperature will come in here-->
                </fieldset>
            </article>
            <fieldset>
                <legend>Temperature</legend>
                <!--Label for Temperature input-->
                <label for="Celsius">Celsius</label><br/>

               <input type="number" id="celsius"/> <br/>

                 <!-- The conversion button -->
                 <button id="temperature"> Convert </button> <br/>
               
               <!-- Label for Temperature output-->
                <input type="number" id="fahrenheit"
              <label for="fahrenheit" id="Fahrenheit"></label>
            </fieldset>
            <aside>
            To convert Celsius to Fahrenheit yourself, use this formular replacing the 'C' with your temperature in celsius: (C x 9/5)+32 
        </aside>
        </div>

        <div id="wgt">
            <figure>
            <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/weight.png" width="200px"/>
            <figcaption>Kilogram to Pound Conversion</figcaption> 
            </figure>
            <article>
                <fieldset>
                    <legend>Weight</legend>
                    <!--Label for weight input-->
                    <label for="kilo">Kilogram</label> <br/>

                    <input type="number" id="kilo"/> <br/>

                    <!--the conversion button-->
                    <button id="kilogram"> convert</button> <br/>

                    <!--label for Weight output-->
                    <input type="number" id="pounds"> <br/>

                    <label for="Pounds"> Pounds</label>
                </fieldset>
            </article>
            <aside>
                To convert kilograms to pounds yourself, use this formula replacing the `kg` with your weight in kilograms: kg x 2.205
            </aside>
        </div>

    
        <div id="dst">

       <figure>
        <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/speedo.png" width="200px"/>
             <figcaption>Kilometer to Mile Conversion</figcaption>
       </figure>
       <article>
        <fieldset>
            <legend>Distance</legend>
            <!--label for distance input-->
            <label for="distance"> Distance</label><br/>

            <input type="number" id="km"/> <br/>

            <!--conversion button-->
            <button id="distance"> convert </button> <br/>

            <!--label for Distance output-->
            <input type="number" id="miles"/> <br/>

            <label for="miles"> Miles</label>
        </fieldset>
       </article>

       <aside>
        To convert kilometers to miles yourself, use this formula replacing the `km` with your distance in kilometers: km &divide; 1.609
       </aside>

        </div>
        <div id="go-home">
            <a href="#Home">
            <img scr="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/home.svg"/>
               </a>
        </div> 

    </body>
<footer>
Learn more about HTML as a part of the IBM Fullstack Cloud Developer Certification
</footer>
</html>

 
