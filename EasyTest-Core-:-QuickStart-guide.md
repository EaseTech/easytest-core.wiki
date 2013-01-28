Lets get up and running quickly with EasyTest Core module.
These are the steps you need to follow:
### Step 1 : Have EasyTest dependency in you pom file
    <dependency>
    <groupId>org.easetech</groupId>
    <artifactId>easytest-core</artifactId>
    <version>0.8</version>
    </dependency>`


### Step 2 : Create a simple Test Class with test method
    
    @RunWith(DataDrivenTestRunner.class)
    @DataLoader(filePaths = { "org/example/data/testExcelData.xls" })
    public class TestExcelDataLoader{
    
      private ItemService itemService = new RealItemService();

    @Test
    public void getExcelTestData(@Param(name="libraryId")
    Float libraryId, @Param(name="itemId")
    Float itemId) {
        System.out.print("Executing getExcelTestData :");
        System.out.println("LibraryId is :" + libraryId + " and Item Id is :" + itemId);
    }

### Step 3: Create you test data file(for above example it would be an excel file with name testExcelData.xls)

     getExcelTestData	itemId	libraryId

                	11567	91475

                	null	0
and so on.

And you have written your first Data Driven Test.
