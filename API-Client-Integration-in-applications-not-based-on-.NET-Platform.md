# Integration as a process
If your application is developed using some other programming language, apart from those of .NET Platform, or for other reasons you prefer not to reference our component in your application, you can use its functionalities by starting it as a process. Contrary to the previous method, the communication is accomplished using input and output files. So, you have to export the required sale data in a pre-defined format in a file, and then the location of this file should be passed as a parameter to the process. After the sale is completed, the process saves the sale information in another file, that you can read from, to obtain the sale information (such as rewarded points, etc).

## Sale creation
As stated above, you will have to pass to the process, a file of CSV type, which contains the sale information, separated by commas. An example content of such a file would be as follows:  
	
	"10390112","Coca Cola 3.5","Drinks","5","0.5", 8
	"10285852","Uje Rugove","Drinks","4","0.3", 8
	"2915828","Garnier Fructis","Beauty products etc.","3","3.5", 0
	
Each row contains information about a sale item, separated by commas whereby each value has the following meanings:

- The first value = barcode of the product or any other code that **uniquely** identifies this product
- The second value = title of the product
- The third value = the category of the product
- The fourth value = quantity
- The fifth value = price per unit
- The sixth value = VAT (0, 8 or 18)

After the sale has been completed, you have to read from another CSV file. This file is created in the same folder, that you provide for the Sale information. 

The name of the file is the same as the one you pass containing the Sale data, except that in this case the extension of the file is ".mana". 

An example of the format of this file is as follows:  

	"10393",0,0,"14","14.2", "0.14", "0"

This file contains only one row, and as before, each value has a different meaning:

- The first value = The Transaction (Sale) ID that uniquely identifies the Sale
- The second value = Redeemed monetary value
- The third value = Redeemed points
- The fourth value = Rewarded points
- The fifth value = Total (does not include the redeemed value)
- The sixth value = Rewarded monetary value
- The seventh value = Discount value

## Integration

In order to invoke this component as a process, you would have to download the appropriate version, or build it yourself. You should place the files at a specific folder and call the executable file `Mana.Cards.Client.exe`

An example how you would do this from command line is as follows: 

	Mana.Cards.Client.exe "C:\Users\xyz\Documents\sale.csv"

The results of the Sale would be found at: `C:\Users\xyz\Documents\sale.mana`

## Sale modification 
You would need this option when somebody returns a product, or you want to make a correction, such as the number of points redeemed. In this case, you have to pass the Sale ID as a second parameter to the process call: 

	Mana.Cards.Client.exe "C:\Users\xyz\Documents\sale.csv" 19230905

where 19230905 would be the Sale ID. The rest of the process is exactly the same as above.

## Sale Cancellation
If for some reason you want to cancel a sale, you should pass the Sale ID returned from the API. For instance, if the Sale ID is 1312931923, you would call the process as follows: 

        Mana.Cards.Client.exe CANCEL 1312931923

## Error and success handling
You have to wait for the process to exit in order to be able to determine whether the operation was successful or not. Exit codes are used to signal success or error of an operation.

In the event of success, the exit code of the process is 0. 

There are two other exit codes that you may encounter that signal an error: 

`403` - You are not authorized to cancel the sale (You can only cancel the sales that were made in the point of sale, whose API keys you're using)

`500` - Other error

## Minimum requirements
Before you integrate this, please make sure that the following conditions are met:  

- The client computer should have .NET Framework installed, minimum version 3.5
- The folder where you place the sale information file does not have write or read restrictions.