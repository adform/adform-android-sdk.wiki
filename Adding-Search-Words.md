Search word targeting functionality allows publishers to pass search words to Adform PPAS via placement tags and target them within Line Items. In order to pass search words to PPAS following configuration needs to be added to the placement:

```java
adView.addSearchWord("category", "books");
adView.addSearchWord("product", "the book");

```