# Welcome to the galapagos wiki!

### Description

Galapagos is a distributed Genetic Programming algorithm. Genetic Programming is the process of evolving a set of mathematical formulas to approximate a desired function. Genetic Programming is suitable for a wide variety of domains but for this project we focused on weather data, specifically to approximate a formula for wet-bulb temperature.

[Tree Structures](https://github.com/snakes-in-the-box/galapagos/wiki/Tree-Structures)

[Genetic Programming](https://github.com/snakes-in-the-box/galapagos/wiki/Genetic-Programming)

[Weather Data](https://github.com/snakes-in-the-box/galapagos/wiki/Weather-Data)


def paperFunct(temp: Double, humidity: Double): Double = {
        temp * atan(0.151977 * pow(humidity + 8.313659, 1/2)) + atan(temp + humidity) - atan(humidity - 1.676331) + 0.00391838 * pow(humidity, 3/2) * atan(0.023101 * humidity) - 4.686035
      }


