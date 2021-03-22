We get the response in JSON format, then we need to parse the json file and perform validations. 

## ShoppingCart.json
<pre>
{
  "cart": {
    "purchaseAmount": 910,
    "username": "Mark Towson"
  },
  "cartItems": [
    {
      "product": "Amul Spray",
      "price": 50,
      "units": 6
    },
    {
      "product": "Nutrela",
      "price": 40,
      "units": 4
    },
    {
      "product": "Cheese Cake",
      "price": 45,
      "units": 10
    }
  ]
}

</pre>

## JsonPath
We can see later how to read the external json file, for now just remember we have a class `Payload` and we are returning the hard coded string in the static method `getCart()`
<pre>JsonPath js = new JsonPath(Payload.getCart());</pre>

## Array Size
Get the number of items in the cart. `CartItem` is an array and basically we need the size of the array
<pre>
  int itemCount = js.getInt("cartItems.size()");
  System.out.println(itemCount);
</pre>

## Get Child Element
To get the purchase amount we can traverse from the parent to the child using the dot(.) operator. Since the data type of amount is number so we have used `getInt()` method.
<pre>
int purchaseAmount = js.getInt("cart.purchaseAmount");
System.out.println(purchaseAmount);
</pre>

## First Element
If we want to interact with the first element of the array, then we need to use the index 0. So if we want to print the first product name in this example.
<pre>
String prodName = js.getString("cartItems[0].product");
System.out.println(prodName);
</pre>

## Iterate Arrays
If we want to iterate the cartItems array and print all the product and their prices.
<pre>
for(int i=0;i&lt;itemCount;i++) {
 String prodName1 = js.getString("cartItems["+i+"].product");
 String amount = js.getString("cartItems["+i+"].price");
 System.out.println("ProductName=" + prodName1);
 System.out.println("Price=" +amount);
}
</pre>

## Conditional Extraction
Lets say we want to fetch how many Nutrela units are sold. By looking at the json we can straight forward apply the index however the nutrela index might change in future based on the sequence how the user is adding items to the cart. So we need to compare the product name first and then using that index we need to fetch the units sold value.
<pre>
for(int i=0;i&lt;itemCount;i++) {
     String prodName2 = js.getString("cartItems["+i+"].product");
     if(prodName2.contentEquals("Nutrela")) {
	   String unitSold = js.getString("cartItems["+i+"].units");
	   System.out.println("Nutrela Units Sold =" +unitSold);
	   break;
     }
}
</pre> 

## Calculation on Values
Lets say we want to calculate the individual product amount and want to validate the sum of the product purchase amount with the cart purchase amount.
<pre>
int productAmount=0;
for(int i=0;i&lt;itemCount;i++) {
	int price = js.getInt("cartItems["+i+"].price");
	int unitSold1 = js.getInt("cartItems["+i+"].units");
	productAmount = productAmount + (price*unitSold1);
    }
assertThat(productAmount,is(equalTo((purchaseAmount))));
</pre>

## Note
Import the below packages for hamcrest assert methods
<pre>
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.Matchers.equalTo;
</pre>