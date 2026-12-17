---
tags:
  - learning
  - typescript
source: https://github.com/sujocyriac/learning/blob/main/typescript/using-type-file-with-type-script/
---

# Using Type File With TypeScript

🛠️ Use Cases for .d.ts Files (Non JS)

1. Providing Types for JavaScript Modules: When consuming JavaScript libraries in a TypeScript project, .d.ts files supply the necessary type information. For example, many popular JavaScript libraries have corresponding type definitions available via the DefinitelyTyped repository.

sujocyriac
what is DefinitelyTyped repository.

GitHub Copilot
The DefinitelyTyped repository is a large, community-driven collection of TypeScript declaration files (.d.ts files) for popular JavaScript libraries. It provides type definitions for libraries that do not natively include TypeScript support, enabling developers to use those libraries in TypeScript projects with proper type checking and IntelliSense.

The repository is hosted on GitHub at https://github.com/DefinitelyTyped/DefinitelyTyped. Developers can install these type definitions via the @types npm scope. For example:

## index.ts

```ts
import { getProductDetails } from "./product";
import { Category} from "./product.type";

const productId = 1;
const product = getProductDetails(productId);

if (product?.productCategory === Category.Electronics) {
     console.log(`Product ID: ${product.id}, Name: ${product.name}, Price: $${product.price}, Category: ${product.productCategory}`);
}
```

## product.ts

```ts
import { Product, Category} from "./product.type";


export const productData: Product[] = [
    { id: 1, name: "Laptop", price: 1000, productCategory: Category.Electronics },
    { id: 2, name: "Phone", price: 500, productCategory: Category.Electronics },
    { id: 3, name: "Tablet", price: 300, productCategory: Category.Clothing },
];

export function getProductDetails(productId: number): Product | undefined {
    return productData.find(product => product.id === productId);
}
```

## product.type.ts

```ts


export enum Category {
    Electronics = "Electronics",
    Clothing = "Clothing",
    Home = "Home" 
}

export interface Product {
    id: number;
    name: string;
    price: number;
    productCategory: Category;
}
```

