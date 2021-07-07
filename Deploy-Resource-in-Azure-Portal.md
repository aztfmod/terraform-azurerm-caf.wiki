Before automation, it is best to start by deploying the resources manually in the Azure portal. This gives you a better understanding about the attributes that the resource accepts, how long a deployment could take, and whether there are any resource dependencies.

# Example - consumption_budgets

In the portal, navigate to cost management -> budgets

<img src="https://user-images.githubusercontent.com/31919569/123758425-7c5b2c80-d8f1-11eb-9154-d99a65cae418.png" alt="landing-page" width="400"/>

Clicking `Add` leads to the next page where the scope can be set to Subscription or Resource Group:

<img src="https://user-images.githubusercontent.com/31919569/123759647-ad882c80-d8f2-11eb-9ab8-d4e9dc74d4c2.png" alt="Subscription scope" width="400"/>

<img src="https://user-images.githubusercontent.com/31919569/123759732-c42e8380-d8f2-11eb-8e6b-2f9a8ea9f39d.png" alt="Resource Group scope" width="400"/>

Consumption budgets provide several filters

<img src="https://user-images.githubusercontent.com/31919569/123760123-21c2d000-d8f3-11eb-84b4-c98a1603f24b.png" alt="filters" width="400"/>

It also requires some other meta data

<img src="https://user-images.githubusercontent.com/31919569/123760237-3d2ddb00-d8f3-11eb-83aa-477a15a28c2d.png" alt="metadata" width="400"/>

In terms of integrations, it can be integrated with action groups

<img src="https://user-images.githubusercontent.com/31919569/123760394-6189b780-d8f3-11eb-96a4-a1aa397fc572.png" alt="integrations" width="400"/>

Once created, verify it in the Azure portal. In the screenshot below, the consumption budget was created at the resource group scope

![](https://user-images.githubusercontent.com/31919569/123760482-76fee180-d8f3-11eb-84fe-4d3d9fd8a3b7.png)