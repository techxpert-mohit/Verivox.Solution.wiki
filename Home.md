Welcome to the Verivox.Solution wiki!
## Code Definition
* The Solution is a console application where it consist of 3 classes: - 
* Program.cs being the client calls a class ProductWrapper.cs which has a method CalculateAnnualCost which takes an input as consumption (as int type).
* CalculateAnnualCost calls two methods (AnnualCostProductA & AnnualCostProductB) from its base class Products and gets the Cost of both the products.
* Based on the cost, following code snippet is executed in CalculateAnnualCost method: - 

`public List<Products> CalculateAnnualCost(int consumption)
        {
            var productACost = base.AnnualCostProductA(consumption);
            var productBCost = base.AnnualCostProductB(consumption);
            if (productACost <= productBCost)
            {
                product.TarrifName = "basic electricity tariff";
                product.AnnualCosts = $"{productACost} (pound/year)";
                products.Add(product);

                product = new Products();
                product.TarrifName = "Packaged tariff";
                product.AnnualCosts = $"{productBCost} (pound/year)";
                products.Add(product);
            }
            else if (productBCost < productACost)
            {
                product.TarrifName = "Packaged tariff";
                product.AnnualCosts = $"{productBCost} (pound/year)";
                products.Add(product);

                product = new Products();
                product.TarrifName = "basic electricity tariff";
                product.AnnualCosts = $"{productACost} (pound/year)";
                products.Add(product);
            }
            return products;
        }`
* The method returns a collection of products with the product which has the minimum cost at the first index and highest cost is on the second index.
* Product class has following properties: - 
` public string TarrifName { get; set; }
  public string AnnualCosts { get; set; }`

* They define as the TarrifName and AnnualCost of a particular product.
* Following is the logic of method AnnualCostProductA: - 
   * costParameter variable takes input of a configurable value (ProductACostParameter) of Product which 22 cents and defined in the App.config file
   * baseCost variable takes input of a configurable value (ProductABaseCost) of Product which 60 pounds (which is created by multiplying 5 pounds with 12 months) and defined in the App.config file
   * tarrif is calculated by multiplying consumption with the costParameter and adding the base cost.

* Following is the logic of method AnnualCostProductB: - 
   * costParameter variable takes input of a configurable value (ProductBCostParameter) of Product which 30 cents and defined in the App.config file
   * baseCost variable takes input of a configurable value (ProductBBaseCost) of Product which 800 pounds and defined in the App.config file
   * staticConsumption takes input of a configurable value (ProductBStaticConsumption) of Product which 4000 kWh/year and defined in the App.config file
   * tarrif is calculated by following logic: -
      * if the consumption is less or equal to the staticConsumption, then the tarrif will be equal to baseCost which is 800 pounds.
      * else a new variable (additionalConsumption) will calculate the difference between consumption and staticConsumption. tarrif will be calculated by multiplying the additionalConsumption and costParameter and adding the baseCost.

## Testing
* The consumption is the governing factor here.
* The bounds for testing is if the consumption is between 3400 kWh/year to 5500 kWh/year, then Packaged tariff product will be beneficial.
* The Program.cs file has multiple test cases where different consumption values are give and a following message appears in the console which suggests which Product will be cheaper to use: - 

<a href="https://ibb.co/N6s7jH5"><img src="https://i.ibb.co/TBkr8F6/Capture.png" alt="Capture" border="0"></a>
