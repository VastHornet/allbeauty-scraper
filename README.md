[Allbeauty Scraper](https://apify.com/getdataforme/allbeauty-scraper?fpr=data)

# AllBeauty Scraper Documentation

**AllBeauty Scraper** is an Apify actor designed to scrape product details effortlessly from [allbeauty.com](https://www.allbeauty.com/). The scraper is efficient, user-friendly, and extracts all relevant product information based on the input URLs provided. This documentation outlines its setup, functionality, and output format to ensure smooth operation.

---

## **Input Format**

The actor accepts a JSON input with the following structure:

```
{
    "urls": [
        "https://www.allbeauty.com/yves-saint-laurent-kouros-eau-de-toilette-spray-100ml/11791489.html?rctxt=default"
    ]
}
```

- **urls**: An array of product page URLs from dillards.com that you want to scrape. You can add multiple URLs to scrape multiple products simultaneously.

---

## **How Allbeauty Scraper Works**

1. **Provide Input**: Add the product URLs in the "urls" field of the input JSON.
2. **Run the Scraper**: Start the actor to fetch and parse data from the provided URLs.
3. **Get Results**: Once the scraper finishes its run, the extracted data is returned in a structured JSON format.

---

## **Output Format**

When the scraper runs successfully, the output will have the following structure:

```
[
    {
        "URL": "https://www.allbeauty.com/yves-saint-laurent-kouros-eau-de-toilette-spray-100ml/11791489.html?rctxt=default",
        "Brand": "Yves Saint Laurent",
        "ProductName": "Yves Saint Laurent Kouros Eau de Toilette Spray 100ml",
        "Status": "Available",
        "Currency": null,
        "Price": "58.95",
        "SKU": "11791489",
        "MPN": null,
        "itemconditon": null,
        "Availability": null,
        "Image": null,
        "Rating": "4.9",
        "Description": [
            "Yves Saint Laurent Kouros is a powerful symbol of the modern man. A fragrance crafted to inspire confidence and success, it's a timeless classic that exudes strength and authority. With its heady blend of herbs, spices and woods, it'll make you stand out in any crowd and captivate those around you.",
            "This iconic scent is an ode to power and the perfect way to show the world that you mean business. Its masculine character is unmistakable, and its charismatic blend of citrus, florals, and musks will draw people in and keep them wanting more.",
            "YSL Kouros is the embodiment of the Yves Saint Laurent man: ambitious, determined and unafraid of taking risks. This fragrance will make you feel invincible, and will give you the confidence to conquer any challenge. Whether you're headed to the boardroom or out for a night on the town, Kouros will be your secret weapon.",
            "The perfect finishing touch to any look, Yves Saint Laurent Kouros is the bold, masculine scent that will make you the envy of everyone you meet. So take a stand, and let your presence be felt with this classic, timeless fragrance.",
            "Please be aware that ingredient lists for products in the Yves Saint Laurent brand are updated regularly. Please refer to the ingredient list on the product package for the most up-to-date list of ingredients to ensure it is suitable for your personal use."
        ],
        "Reviews": [
            {
                "reviewby": "Steve",
                "description": "This reformulated version without the silver shoulders on the bottle is disastrous compared to the original.   Longevity is fleeting. Projection immense for about twenty minutes.  The original had the great projection for hours and hours and longevity was all day and all night.   Such a shame to destroy a masterpiece of artful perfumery.   Get an original and fork out your cash or buy this waste your cash! ",
                "datePublished": "2023-07-30",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette Spray 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 1
                }
            },
            {
                "reviewby": "Jemma Beckham",
                "description": "My dad has used this for years and wonâ€™t have anything else! ",
                "datePublished": "2019-12-20",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Terry Smith",
                "description": "Favourite Menâ€™s Fragrance.",
                "datePublished": "2019-12-15",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Barbara Higton",
                "description": "Delivered fast, fair price. ",
                "datePublished": "2023-05-22",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Mr & Mrs K ",
                "description": "Hubby's birthday present, he loves it ",
                "datePublished": "2023-05-21",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "drew ",
                "description": "X x x x x x x x x x ",
                "datePublished": "2023-05-19",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "tracy murray",
                "description": "I've used it for years",
                "datePublished": "2023-05-19",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Dustydog",
                "description": "One of the best beau de toilette on the market and this time keenly priced.",
                "datePublished": "2023-05-15",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Andrew Gartell",
                "description": "always liked this",
                "datePublished": "2023-05-15",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            },
            {
                "reviewby": "Steven Johnson",
                "description": "A favourite of mine at a good price",
                "datePublished": "2023-05-14",
                "itemReviewed": "Yves Saint Laurent Kouros Eau de Toilette 100ml",
                "reviewRating": {
                    "@type": "Rating",
                    "worstRating": 0,
                    "bestRating": 5,
                    "ratingValue": 5
                }
            }
        ]
    }
]
```

### **Explanation of Fields**

- **name**: The product name as displayed on the website.
- **ProductID**: A unique identifier for the product.
- **Categories**: An array of categories the product belongs to.
- **ImageUR**: The URL of the product image.
- **URL**: The source URL of the product page.
- **Brand**: The brand of the product.
- **Price**: The current price of the product.
- **Sku**: The numerical value of the price.
- **Status**: It will show the available status
- **Description**: Descritpion of the products
- **Reviews**: Reviews of the products

---

## **Features**

- **Customizable Input**: Add as many product URLs as needed.
- **Detailed Output**: Extracts comprehensive product information, including pricing, categories, and images.
- **Reliable Scraping**: Optimized to handle allbeauty.com’s structure and ensure accurate data extraction.

---

## **Important Notes**

1. **Use Proxies**: For consistent results and to avoid potential IP bans, enable proxies when running the scraper.
2. **Data Freshness**: Ensure the URLs provided are valid and accessible.

---

## **Support**

For custom requirements, troubleshooting, or bug reports, contact us at:

- **Email**: [support@getdataforme.com](mailto:support@getdataforme.com)
- **Contact Form**: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

When reaching out, please include the email subject "Allbeauty Scraper Support" to ensure prompt assistance.

---

Thank you for using the Allbeauty Scraper!