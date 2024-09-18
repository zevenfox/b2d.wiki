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

## Use Cases
Use case Number: 00001
* Actor: Guest User
* Action: Login
* Description: A Guest User can register an account or log in to access additional features such as investing or registering as a startup company.

Use case Number: 00002
* Actor: Guest User
* Action: Sign up as a startup
* Description: A Guest User can sign up as a start-up by answering the company information in the form.

Use case Number: 00003
* Actor: Guest User
* Action: Sign up as an investor
* Description: A Guest User can sign up as an investor by answering personal information in the form.

Use case Number: 00004
* Actor: Investor
* Action: View all the Startup Companies
* Description: An Investor can browse the list of startup companies available on the platform.

Use case Number: 00005
* Actor: Investor
* Action: Invest in a startup company
* Description: An Investor can invest in any company available as long as the minimum funds needed are reached.

Use case Number: 00006
* Actor: Investor
* Action: View Detailed Startup Profile
* Description: An Investor can view detailed profiles of startup companies, including their funding request, business plan, team members, and other relevant information to make an informed investment decision.

## Use Case
Use case Number: 00007
* Actor: Startup Company
* Action: Accept or Decline the Deal
* Description: A Startup should be able to decide whether to accept or decline the deal.

Use case Number: 00008
* Actor: Startup Company
* Action: Create and Post Funding Request
* Description: A registered Startup Company can create a funding request, including details such as the amount needed, project description, and business plan. This request is then posted on the platform for potential investors to view and consider.

Use case Number: 00009
* Actor: Startup Company
* Action: Track funding status
* Description: A Startup Company should be able to view the total funding at their own funding profile via a progress bar.

Use case Number: 00010
* Actor: Startup Company
* Action: Login and logout
* Description: A Startup Company should be able to perform basic actions like login and logout.

Use case Number: 00011
* Actor: Platform Admin
* Action: View deals
* Description: The Platform Admin should be able to view all upcoming deals that are proposed.

Use case Number: 00012
* Actor: Platform Admin
* Action: View user’s info
* Description: The Platform Admin should be able to view user’s info such as name or email.

Use case Number: 00013
* Actor: Platform Admin
* Action: Notification of payment
* Description: The Platform Admin should be able to send a payment notification manually via email for both startup and investor.


