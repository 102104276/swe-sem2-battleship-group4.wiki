[WIP]

The following is a list of preferred standards to follow when coding the Battleship game:


- Variable definitions should follow the format as follows when defined as private fields that are not temporary:

private string _shipName = "Submarine";


- Methods should be formatted as follows, and name capitalisation should follow as well:

public Ship( string shipName, int shipSize )
{
    //Set the ship's name and size.
    _shipName = shipName;
    _shipSize = shipSize;
}


- When writing if statements, format as follows:

if(_ship.IsAt(64,64) && variable > 1)
{
    //Do something
}