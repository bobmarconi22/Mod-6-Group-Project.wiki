## Businesses - CRUD
- Users should be able to view all businesses.
- Users should be able to add their own business.
- Users should be able to update their business information.
- Users should be able to delete their business.

        Required:
            - Name
            - Description
            - Images
            - Hours
            - Business type(Restaurant/Services)
            - Category(American, Plumbing, Korean, Carpentry)(At least 1, max 3)
            - Address
            - avg price (num of $)

        Optional:
            - Menu/Areas of Expertise (Up to 5 highlights)
            - Website
            - Number

        Accesses:
            - Reviews

## Reviews - CRUD
- Users should be able to view all reviews on a business.
- Users should be able to add a review to a business
- Users should be able to update their review on a business.
- Users should be able to delete their review from a business.

        Required:
            - Auth
            - Review
            - Rating

        Optional:
            - Review Images

        Accesses:
            - User (First Name/Last Name/Location/etc.)
            - Business (Name/Existing Reviews/ect.)

## Search/Filter - CRU
- Users should be able to search by name, category, and or price.
- Users should be able to view the results of their search.

        Search Contents:
            - Name: text box
            - Category: Select Restaurant / Service
            - Tags: Radio R-Tags / S-tags (or search, can select multiple)
            - Price: Radio '$$$$$' select

## Images - CRD
- Users should be able to view all images on an associated business.
- Users should be able to add an image to either their business or a business they have visited.
- Users should be able to remove their images from a business.

        Required:
            - Preview Image

        Accessed through:
            - BusinessId
            - UserId
            - ReviewId (nullable)

## Bonus: Google Maps API
- Users should be able to see business locations on google maps.

- Add location to search
- Add get directions

## Bonus: Friends
- Users should be able to view their friends reviews and images.
- Users should be able to add new friends.
- Users should be able to remove friends.

