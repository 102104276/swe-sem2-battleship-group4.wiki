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

- For loops are ideally done as follows:

int i;
for(i = 0; i < 50; i ++)

{

    //Do something

}

- All in all, a sample for a simple object class would be as follows:

public class Writer

{

    private string _prefix = "Not ";
    public Writer(string textToWrite)

    {

        //Example output: "Not an apple"
        Console.WriteLine(_prefix + textToWrite);

    }

}
