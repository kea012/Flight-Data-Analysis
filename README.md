# Flights Data Analysis
 
Authors: [Kenny Ea]
         [Michael Camacho]
         [Chris Hernandez]
         [Chrisine Kim] 
         [Skyles Kauv] 
         [Tianna Huang] 

## Project Description

The main question we wanted to answer was if we can predict how long of an arrival delay a flight may
have? More specifically we wanted to investigate whether the length of the delay is more dependent on the
airline, where the flight is going or coming from, or the weather conditions that day. In order to answer this
question we started by joining the flights, planes, and weather data sets by various key features such as
tailnum. We used multiple-linear regression for our model. We also applied forward selection to determine
what three predictors were the most significant. We determined which new feature to add at every iteration
by choosing the variable that led to the most improvement in the adjusted R2 value.
