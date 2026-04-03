<div align="center">
  <h3> Change Account Status From Profile </h3>
  <hr>
  <p>Compatibility: SMF 2.1.X, Simple Machines</p>
  <hr>
</div>

<div align="center">
  
[![GitHub issues](https://img.shields.io/bitbucket/issues/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/issues)
[![GitHub watchers](https://img.shields.io/github/watchers/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/watchers)
[![GitHub forks](https://img.shields.io/github/forks/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/fork)
[![GitHub stars](https://img.shields.io/github/stars/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/stargazers)
[![License](https://img.shields.io/github/license/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/blob/main/LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/danielcshn/smf_change_account_status_from_profile?style=for-the-badge)](https://github.com/danielcshn/smf_change_account_status_from_profile/commits/main)

</div>

---

## Description:
This modification allows forum administrators and moderators to manage user account activation states directly from the member's profile. It provides a simple way to toggle an account between "Activated" and "Pending" status without needing to go through complex admin menus.

## Features:
- Adds an "Account Status" dropdown to the "Account Settings" section of a user's profile.
- Controlled by the 'Moderate Forum' permission.
- Automatically generates a syncronized validation code when an account is set to "Pending", ensuring that system-generated activation emails contain working links.
- Seamless integration with the SMF 2.1.x codebase.

## How to use:
1. Install the package through the SMF Package Manager.
2. Go to the profile of the user you wish to modify.
3. Select "Account Settings" from the profile menu.
4. Locate the "Account Status" field.
5. Change the status to "Activated" or "Pending" as required.
6. Click "Change profile" to save.

---

## 📝 License

```
MIT License

Copyright (c) 2026 danielcshn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```