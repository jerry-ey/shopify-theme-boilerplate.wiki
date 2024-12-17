## Steps
1. Remove `{% section %}` tags
2. Move surrounding code into their own sections
3. Replace the Liquid template with a JSON template
4. Add in references to the sections into your new JSON template

## Examples

`/template/product.liquid`
![CleanShot 2024-12-17 at 07 51 32@2x](https://github.com/user-attachments/assets/0d00201c-3d79-4d16-b0d5-a0a92d05546e)

1. Remove `{% section %}` tags
![CleanShot 2024-12-17 at 07 54 26@2x](https://github.com/user-attachments/assets/8540d030-9297-4f98-a612-47cc886e354f)

2. Move surrounding code into their own sections
`/sections/product-bottom.liquid`
![CleanShot 2024-12-17 at 07 54 26@2x](https://github.com/user-attachments/assets/ecad1b9d-72c1-4a84-8cd6-704c816f8a45)

3. Replace the Liquid template with a JSON template
![CleanShot 2024-12-17 at 08 01 14@2x](https://github.com/user-attachments/assets/f16ea785-ab6b-473a-a26f-cc2be2a0d444)

4. Add in references to the sections into your new JSON template
![CleanShot 2024-12-17 at 08 01 59@2x](https://github.com/user-attachments/assets/ca8f5fc0-4d6a-4a7e-9d4b-efac2a786b59)


## Ref

- https://shopify.dev/docs/storefronts/themes/os20
- https://www.youtube.com/watch?v=DO9JUW-6WN8
- https://www.youtube.com/@CodewithChristheFreelancer