### Icons are making my bundle huge

The icons should be tree-shaken from bundles. More often than not when they aren't being removed from the bundle it is due to an import from a CommonJS entry point (the `lib` folder) or a misconfiguration by the bundler or framework.

Here's a quick example with create-react-app:

<details>
<summary>With only icons-react</summary>

![Screen Shot 2020-11-17 at 14 51 56](https://user-images.githubusercontent.com/3901764/99446539-96a54480-28e4-11eb-9540-79c8d0f57b78.png)

![Screen Shot 2020-11-17 at 14 50 49](https://user-images.githubusercontent.com/3901764/99446792-a6248d80-28e4-11eb-8e8d-9d77044e6c07.png)
</details>

<details>
<summary>With carbon-components-react and icons-react</summary>

![Screen Shot 2020-11-17 at 14 52 22](https://user-images.githubusercontent.com/3901764/99446936-b0df2280-28e4-11eb-8d95-566ced803853.png)
![Screen Shot 2020-11-17 at 14 52 37](https://user-images.githubusercontent.com/3901764/99446959-b2104f80-28e4-11eb-88c5-1611c20a5eda.png)

</details>
