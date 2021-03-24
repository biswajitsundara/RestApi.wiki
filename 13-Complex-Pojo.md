Let's look into a complex json file and build pojo class for the same.

### product.json
<pre>
{
      "url": "https://myshop.com",
      "category": "retail",
      "country": "India",
      "products": {
            "laptops": [
                  {
                        "name": "Dell Inspiron 5509",
                        "price": 62000
                  },
                  {
                        "name": "HP 2005FT Envy",
                        "price": 42000
                  },
                  {
                        "name": "Sony vio",
                        "price": 55000
                  }
            ],
            "mobiles": [
                  {
                        "name": "Samsung Galaxy",
                        "price": 52000
                  },
                  {
                        "name": "Redmi Note 5",
                        "price": 28000
                  }
            ]
      },
      "contact":"670-5454"
}
</pre>

### TestCase.java
<pre>
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import org.testng.Assert;
import org.testng.annotations.Test;

import com.google.gson.Gson;
import com.google.gson.JsonSyntaxException;

public class TestCase {

    public static String getProdResponse() throws IOException {
        String filename = "./data/prod.json";
        String jsonResponse = new String (Files.readAllBytes(Paths.get(filename)));
        System.out.println(jsonResponse);
        return jsonResponse;
    }

    @Test
    public void executeTest() throws JsonSyntaxException, IOException {
        Gson gson = new Gson();
        Shop shop = gson.fromJson(getProdResponse(), Shop.class);

        //Get the url from the response
        System.out.println(shop.getUrl());

        //Get the price of dell laptop
        int price = shop.getProducts().getLaptops().get(0).getPrice();
        System.out.println(price);


        //Better approach without index
        List<Laptops> laptops = shop.getProducts().getLaptops();
        for(int i=0;i&lt;laptops.size();i++) {
            if(laptops.get(i).getName().contentEquals("Sony vio")) {
                System.out.println(laptops.get(i).getPrice());
                break;
            }
        }

        //Compare a list to json array
        String[] mobiles= { "Samsung Galaxy","Redmi Note 51"};
        List<String> expectedlList= Arrays.asList(mobiles);

        List<String> actualList= new ArrayList<String>();
        List<Mobiles> mobileList = shop.getProducts().getMobiles();

        for(int j=0;j&lt;mobileList.size();j++) {
            actualList.add(mobileList.get(j).getName());
        }

        Assert.assertTrue(actualList.equals(expectedlList));

    }
}
</pre>

### Shop.java
<pre>
public class Shop {
      
      private String url;
      private String category;
      private String country;
      private String contact;
      private Products products;
      
      public String getUrl() {
            return url;
      }
      public void setUrl(String url) {
            this.url = url;
      }
      public String getCategory() {
            return category;
      }
      public void setCategory(String category) {
            this.category = category;
      }
      public String getCountry() {
            return country;
      }
      public void setCountry(String country) {
            this.country = country;
      }
      public String getContact() {
            return contact;
      }
      public void setContact(String contact) {
            this.contact = contact;
      }
      public Products getProducts() {
            return products;
      }
      public void setProducts(Products products) {
            this.products = products;
      }            
}
</pre>

### Products.java 
<pre>
public class Products {

    private List<Laptops> laptops;
    private List<Mobiles> mobiles;
    
    public List<Laptops> getLaptops() {
        return laptops;
    }
    public void setLaptops(List<Laptops> laptops) {
        this.laptops = laptops;
    }
    public List<Mobiles> getMobiles() {
        return mobiles;
    }
    public void setMobiles(List<Mobiles> mobiles) {
        this.mobiles = mobiles;
    }
}
</pre>

### Laptops.java
<pre>
public class Laptops {
    
    private String name;
    private int price;
    
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public int getPrice() {
        return price;
    }
    public void setPrice(int price) {
        this.price = price;
    }
}
</pre>

### Mobile.java
<pre>
public class Mobiles {
    
    private String name;
    private int price;
    
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public int getPrice() {
        return price;
    }
    public void setPrice(int price) {
        this.price = price;
    }
}
</pre>