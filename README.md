# Microsoft-Entra-ID-IAM-Lab
A hands-on Microsoft Entra ID lab demonstrating IAM fundamentals through Joiner, Mover, and Leaver (JML) workflows.

<h2>Project Overview</h2>
This project demonstrates foundational Identity and Access Management (IAM) tasks using Microsoft Entra ID Free.

The lab uses a fictional organization, Northstar Solutions, to practice employee identity lifecycle management through Joiner, Mover, and Leaver (JML) scenarios.

The goal is to gain hands-on experience with user provisioning, security group management, employee information updates, and account deactivation.

<h2>Tools and Environment</h2>

- <b>Microsoft Entra ID Free</b>
- <b>Windows</b>
- <b>GitHub</b>
- <b>Microsoft Entra admin center</b>

<h2>Lab Scenarios</h2>

<b>1. Joiner: Alice Johnson</b>

<b>Objective:</b> Practice onboarding a new employee.

Tasks completed:

- <b>Created a Microsoft Entra ID user account.</b>
- <b>Created an HR Department security group.</b>
- <b>Added the employee to the HR Department group.</b>
- <b>Updated employee job information.</b>
- <b>Verified group membership.</b>

<b>2. Mover: Bob Williams</b>

<b>Objective:</b> Practice managing an employee's identity during a department transfer.

Tasks completed:

- <b>Created an IT Department security group.</b>
- <b>Created the employee's user account and added him to the IT Department group.</b>
- <b>Created a Finance Department security group.</b>
- <b>Updated the employee's job title and department information.</b>
- <b>Added the employee to the Finance Department group.</b>
- <b>Removed the employee from the IT Department group.</b>
- <b>Verified the updated group membership.</b>

<b>3. Leaver: Emily Carter</b>

<b>Objective:</b> Practice basic employee offboarding.

Tasks completed:

- <b>Created the employee's user account.</b>
- <b>Added the employee to the HR Department group.</b>
- <b>Disabled the employee's account.</b>
- <b>Removed the employee from the HR Department group.</b>
- <b>Verified that the account was disabled and group membership was removed.</b>

<h2>Key IAM Concepts Practiced</h2>

- <b>User provisioning</b>
- <b>Identity lifecycle management</b>
- <b>Joiner, Mover, and Leaver workflows</b>
- <b>Security groups</b>
- <b>Group membership management</b>
- <b>Employee attribute updates</b>
- <b>Account deactivation</b>
- <b>Access removal through group membership</b>

<h2>Important Notes and Limitations</h2>
This project uses fictional employee information and a Microsoft Entra ID Free tenant.

Group membership alone does not grant access to applications or resources. Actual access depends on separate application and resource assignments.

This lab demonstrates basic account deactivation and group removal. A complete real-world offboarding process would also include reviewing active sessions, application access, direct permissions, and other access paths.

Premium features such as certain Conditional Access and identity governance capabilities are outside the scope of this initial lab.

<h2>Project Structure</h2>
The supporting project documentation and screenshots are organized into the following folders:

- <b>01-Group-Creation</b>
- <b>02-User-Provisioning</b>
- <b>03-Group-Membership</b>
- <b>04-Documentation</b>

Screenshots are intended to show the completed lab tasks while protecting personal account and tenant information.

<h2>What I Learned</h2>
Through this project, I gained practical experience managing user accounts and security groups in Microsoft Entra ID. I also learned how Joiner, Mover, and Leaver workflows support identity lifecycle management and why account attributes and group memberships must be managed separately.

This project is part of my continued hands-on learning in Identity and Access Management.
