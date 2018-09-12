It is quite simple.

* Make your test to extend `RealmTesterBase`
* Include the class or classes where your realm is declared at`@PrepareForTest` annotation
* Prepare Mocking-Realm onto the @before method
* Provide fields with annotations as shown below. This is optional.
* Make each test method to have Mocking-Realm clear its data
* good luck


```Java
@PrepareForTest({TestRealmApp.class})
public class TestingWithRealm extends RealmTesterBase {

    @Before
    public void before() throws Exception {

        RealmTester.prepare();

        //please let Mocking-Realm know about your model's annotations
        //reflection doesn't allow to figure each realmModel's primary, ignored or indexed fields.
        RealmTester.addAnnotations( RealmAnnotation.build(Address.class)
                .primaryField(AddressFields.ADDRESSID)
                .indexedFields(AddressFields.NAME, AddressFields.DATEUPDATED, AddressFields.TIMESVISITED));
    }

    @Test
    public void testAddressProvider(){
        //clear the data stored before each test
        RealmTester.clearData();
    } 
}
```