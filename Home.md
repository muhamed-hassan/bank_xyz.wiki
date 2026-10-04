![548888206-a0814447-4d99-4e04-afcf-8e7410ab5bb1](https://github.com/user-attachments/assets/0c6404d5-9887-47fa-a104-026acc79c9bd)

***

# Perquisite:

[Full example](https://github.com/muhamed-hassan/relational_dbms_foundation/wiki/Full-example)

***

# High level overview over the application functionality:

![Use case diagram](https://github.com/user-attachments/assets/bf4b617d-3289-493b-aa4e-3904da54fb19)

***

### How the domain-layer shall be implemented later?

* CustomerService::openBankAccount(Customer customer) : void
  - CustomerRepository::[create a new record of customer information]

* CustomerService::issueBankCard(int customerId, int bankCardTypeId) : void
  - CustomerRepository::[load customer record by its id]
  - BankCardRepository::[load the required record of bank card type using its id]
  - IssuedBankCardRepository::[create a new record from type IssuedBankCard using the previous information beside filling the date of dateOfIssuance field]

* CustomerService::intiateTransaction(int customerId, int bankTransactionTypeId, float amount)
  - CustomerRepository::[load customer record by its id]
  - BankTransactionRepository::[load the required record of bank transaction type using its id]
  - TransactionRepository::[create a new record from type Transaction using the previous information beside filling the date of occurredOn field]

* CustomerService::borrowLoan(int customerId, int loanTypeId) : void
  - CustomerRepository::[load customer record by its id]
  - LoanRepository::[load the required record of loan type using its id]
  - BorrowedLoanRepository::[create a new record from type BorrowedLoan using the previous information beside filling the date of borrowingDate field]

* AdministrativeService
  - getAvailableBankCardTypes() : ArrayList<BankCard>
  - getAvailableLoanTypes() : ArrayList<Loan>
  - getAvailableBankTransactionTypes() : ArrayList<BankTransaction>