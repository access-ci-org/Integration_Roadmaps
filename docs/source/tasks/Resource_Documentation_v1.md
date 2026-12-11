# Resource Documentation v1

Infrastructure Integration Roadmap Task

**Task Type(s)**: Support  
**Start by phase**: Integration  
**Complete by phase**: Operations  
**RP role(s)**: Documentation contact(s)

## Summary

Every ACCESS allocated resource has a Resource Documentation page on the ACCESS Support Portal at [support.access-ci.org/documentation/resources](https://support.access-ci.org/documentation/resources). The page is not intended to replace or duplicate information the RP has on their own local web pages. Rather, it is designed to be a concise description of key characteristics of an RP that the ACCESS Resource Advisor (ARA) can quickly point users to. The page gives researchers one consistent place to find how to get an account, log in, submit jobs, find software, move data, and get help on your resource, with links back to your own user guide for the full detail. The same content is published through the ACCESS Support API so that other ACCESS services can use it.

ACCESS Support builds the page for you from your existing documentation once your integration starts. Your part of this task is to review the draft page, report anything that is wrong or missing, and approve it. Expect about one hour of a documentation contact's time for the initial review, and a short check whenever your documentation changes.

### Required RP Actions to Complete the Resource Documentation Task

1. **Review the draft page.** ACCESS Support drafts the page when your integration starts and sends your documentation contact a link. Read it against your own documentation. Try asking questions of the chatbot scoped to your documentation.
2. **Report corrections.** Open a ticket for anything that is inaccurate, out of date, or missing. One ticket per resource is fine; list every correction in it.
3. **Approve the page.** Reply on the ticket, or open one if you had no corrections, stating that the page is approved. The badge is verified on your approval.
4. **Tell us when your documentation changes.** ACCESS Support reviews and updates the page periodically, but a ticket from you gets changes in sooner. Open one whenever your queues, software, login method, or support contacts change.

## Prerequisite tasks

- [*Infrastructure Description v3*](Infrastructure_Description_v3.md)

## Support Information

For assistance with this task see the *Support Information* section in the *Integration Roadmap Description*.

## Detailed Instructions

### What ACCESS Support builds

When a new resource provider starts the integration roadmap, ACCESS Support is notified and creates the Resource Documentation page from your public user guide and the information in CiDeR. A finished page has these sections; each one links to the matching part of your own documentation.

- **Description**: A short summary of the resource and what it is suited for.
- **Get Support**: Links to your user guide, software list, job submission guide, allocation and usage pages, problem reporting, and FAQ.
- **Get an account**: How to request an account. The page also shows whether an RP account is required.
- **Submitting jobs**: How jobs are submitted, and a queue specifications table listing each queue's purpose, node hardware, node count, and maximum wall time. Where XDMoD data is available, the table also shows recent wait times, wall times, and job counts per queue.
- **Software**: The most used software on the resource, ranked from XDMoD job data where the ACCESS Metrics team receives your scheduler logs, otherwise the module list your resource publishes to the Software Documentation Service, plus a link to your full software list.
- **Storage**: File systems, quotas, and external storage.
- **File transfer**: Supported transfer methods.
- **Login**: SSH login nodes, whether MFA is required, and, where available, ACCESS OnDemand.
- **Datasets**: Public datasets hosted on the resource, if any.

Resources that belong to one system, such as its CPU and GPU partitions, are presented as a resource group: an overview page for the system that links to a full page for each resource.

You do not need to prepare content in a particular format. ACCESS Support works from whatever you already publish.

### Reviewing the draft

ACCESS Support will send the documentation contact(s) listed in CiDeR a link to the draft page. Check that:

- every statement about accounts, login, queues, and storage matches your current documentation;
- every link goes to the right page on your site;
- the queue specifications table matches your scheduler configuration;
- nothing that a new user needs on day one is missing.

### Reporting corrections and approving

Open a ticket using the [Internal ACCESS and Resource Provider Request](https://operations.access-ci.org/open-operations-request/) form, titled *Resource Documentation review – [your resource name]*. List each correction with the section it belongs to and the URL on your site that has the correct information.

When the corrections are in place, ACCESS Support will ask you to confirm. Your confirmation on the ticket completes the task and verifies the badge. If the draft needs no changes, open the same ticket and say the page is approved.

### Keeping the page current

ACCESS Support maintains the page and reviews it periodically against your published documentation, so it will change over time without action from you. You do not need to wait for that: if you have changed your documentation, or you notice something on the page has gone stale, open a ticket with the same title format and it will be updated. Changes made in CiDeR, such as the resource description or status, flow through automatically.

### How the page is used elsewhere

The content of every Resource Documentation page is also published through the ACCESS Support API, so the ACCESS Resource Advisor and the ACCESS Chatbot draw on it when they recommend or answer questions about your resource. Keeping the page accurate keeps those answers accurate.

### Where the software and queue data comes from (optional)

Two other badges on the roadmap feed this page. Neither is required for this badge, but the page is fuller with them.

- **ACCESS Performance Metrics.** When the ACCESS Metrics team receives your scheduler logs, XDMoD can identify the most used applications on your resource, and the Software section ranks them by job count. The same XDMoD data supplies the wait times, wall times, and job counts in the queue specifications table. See [*Performance Data Reporting v1*](Performance_Data_Reporting_v1.md).
- **ACCESS Software Publishing.** Publishing your software module information through the Information Publishing Framework (IPF) makes it available in the Software Documentation Service. The page uses that list when XDMoD software data is not available for your resource. See [*Publish Dynamic Resource Information v2*](Publish_Dynamic_Resource_Information_v2.md), which also covers asking ACCESS Operations to run IPF for you.

Until either is in place, the Software section shows only the link to your own software list.

---

<sub>
<ul class="document-meta-data">
    <li><strong>Status</strong>: Production</li>
    <li><strong>Version</strong>: v1</li>
    <li><strong>Task Expert(s)</strong>: Vikram Gazula, ACCESS Support</li>
</ul>
</sub>
<br/>
<br/>
