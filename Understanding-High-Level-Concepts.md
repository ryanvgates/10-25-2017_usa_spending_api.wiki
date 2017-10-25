It's important to understand the high level concepts that the [USA Spending API](https://api.usaspending.gov/) deals with.

# awards

You can get a list of the awards by making the following request in Postman.

    https://api.usaspending.gov/api/v1/awards/

It would look like the below screenshot.

<img src="https://github.com/ryanvgates/10-25-2017_usa_spending_api/blob/master/images/Getting_Awards_Endpoint_2017-10-24%2022-32-25.png?raw=true" alt="Postman Screenshot"></img>

The award represents the transaction from a government agency to a third party. In this case, there is an awarding_agency and a funding_agency. The organization receiving the award is the recipient.

# recipients

You can get a list of the recipients by making the following request in Postman.

    https://api.usaspending.gov/api/v1/references/recipients/

It would look like the below screenshot.

<img src="https://raw.githubusercontent.com/ryanvgates/10-25-2017_usa_spending_api/master/images/Getting_Recipients_Endpoint_2017-10-24_22-56-19.png"></img>

The recipients will be the organizations receiving payment for some goods or services and will be referenced within the reward.

# cfda (Catalog of Federal Domestic Assistance)

You can get a list of the Catalog of Federal Domestic Assistance(cfda) programs by making the following request in Postman.

`https://api.usaspending.gov/api/v1/references/cfda/`

<img src="https://raw.githubusercontent.com/ryanvgates/10-25-2017_usa_spending_api/master/images/Getting_CFDA_Programs_Endpoint_2017-10-25_0-17-14.png"></img>

The cfda programs are the ones that are allocated for in the budget.