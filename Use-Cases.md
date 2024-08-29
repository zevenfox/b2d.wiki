## Diagram

<img width="513" alt="Screenshot_2567-08-29_at_13 50 14" src="https://github.com/user-attachments/assets/140d0b86-ecc8-42aa-9025-80d5e74d355e">

## Roles & Actions

1. **Guest User**
   - Can view all the startup companies without registering or logging in.
   
2. **Investor**
   - **Login and Register**: Investors must create an account to invest in startup companies.
   - **Invest on a Startup Company**: After logging in, investors can choose startups to invest in.
   - **Await Response**: Once the investment offer is made, the startup company can either accept or decline the deal.

3. **Startup Company**
   - **Register as a Startup Company**: Startups must sign up and provide necessary information to post funding requests.
   - **Accept or Decline Investment**: After receiving an investment offer, startups can accept or decline the deal proposed by the investor.

4. **Admin**
   - **Monitor Deals**: Admins have oversight over the investment process and help manage deal approvals (acceptance or decline).

### Platform Flow

- **Guest Users** can explore startup companies, but further actions (e.g., investments) require login and registration.
- **Investors** can:
  - Register on the platform,
  - Choose startups to invest in,
  - Await the decision from the startup company.
- **Startup Companies** can:
  - Register,
  - Respond to investment offers (accept or decline).
- **Admins** play a supervisory role in ensuring the smooth operation of the deal process, especially in managing deal decisions.

## Use Case 
Use case Number: 00001
* Actor:Guest User
* Action:View all the Startup Companies
* Description:A Guest User can browse the list of startup companies available on the platform.They can view basic information without registering.

Use case Number: 00002
* Actor:Guest Guest User
* Action:Login and Register
* Description:A Guest User can register an account or log in to access additional features such as investing or registering as a startup company.

Use case Number: 00003
* Actor:Guest Investor
* Action:Invest on a startup company
* Description:An investor can invest in any company available as long as minimum funds needed are reached.

Use case Number: 00004
* Actor:Startup Company, Admin
* Action:Approve or Decline the Deal
* Description:Once an investment offer is made by an Investor, the Startup Company can either accept or decline the deal. 
The Admin may oversee this process to ensure compliance with platform policies.

Use Case Number: 00005
* Actor: Startup Company
* Action: Create and Post Funding Request
* Description: A registered Startup Company can create a funding request, including details such as the amount needed, project description, and business plan. This request is then posted on the platform for potential investors to view and consider.

Use Case Number: 00006
* Actor: Investor
* Action: View Detailed Startup Profile
* Description: An Investor can view detailed profiles of startup companies, including their funding request, business plan, team members, and other relevant information to make an informed investment decision.

Use Case Number: 00007
* Actor: Platform Admin
* Action: Review and Approve Startup Profiles
* Description: The Platform Admin reviews the profiles of startups before they are posted on the platform to ensure they meet all the requirements and comply with the platform's policies.

