# Lesson 62: Automated debugging

**Source:** [Automated debugging — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/automated-debugging)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The production-only error problem and why manual log debugging is slow
- A scheduled GitHub Action that delegates detection and fixing to CLD
- The five stages of the automated workflow, from log fetch to pull request
- A real example: an invalid model identifier hiding in production configuration
- Implementation considerations: permissions, limits, deduplication, timing

CLD isn't just for writing code in your editor. It can also monitor your production applications and automatically fix errors as they occur. This creates a powerful automated debugging workflow that can catch and resolve issues before they impact your users — monitoring usage after deployment, then debugging the errors it finds.

## The Problem: Production-Only Errors

One of the most frustrating debugging scenarios is when your application works perfectly in development but fails in production. You might test everything locally, deploy with confidence, only to discover that certain features aren't working in the live environment.

Consider a simple chatbot application that works flawlessly during local testing. You can ask questions, generate spreadsheets with fake data, and everything responds as expected. But when you deploy the same code to AWS Amplify and run identical tests, the spreadsheet generation fails silently — the request goes through, but no data appears, and no obvious error surfaces in the UI.

## Traditional Debugging Approach

Typically, you'd need to:

- Hunt through CloudWatch logs to find error messages
- Parse complex error details and stack traces
- Manually debug why the code behaves differently in production
- Fix the issue and redeploy

This process can be time-consuming, especially when dealing with cryptic error messages like "The provided model identifier is invalid" buried in extensive log output. The debugging itself is rarely hard once the error is found; finding and contextualizing it is the expensive part — and it's exactly the part an agent is good at.

## Automated Error Detection and Fixing

Instead of manual debugging, you can create a GitHub Action that runs automatically every day to monitor your production environment. This workflow delegates the entire debugging process to CLD.

Here's how the automated workflow operates:

1. **Setup**: The GitHub Action checks out your repository, installs dependencies, and sets up CLD
2. **Log Analysis**: Uses AWS CLI to fetch CloudWatch logs from the last 24 hours
3. **Error Processing**: CLD analyzes the logs, removes duplicates, and identifies unique errors worth fixing
4. **Fix Implementation**: CLD attempts to fix each error by investigating the codebase and modifying the appropriate code
5. **Pull Request Creation**: Commits the fixes and automatically opens a pull request for review, with an explanation a human can check before anything merges

You stay in the loop at the merge decision, which is the right place: detection and first-draft fixes are automated, judgment about shipping is not.

## Real-World Example

In the chatbot example, CLD discovered that the production environment was using an invalid model identifier. The error occurred because of a typo in the model ID that was only referenced in production configuration — which is why local testing never caught it.

CLD identified the issue, found the correct model ID format, and updated the configuration file. The fix was then committed with a clear explanation of what went wrong and how it was resolved, in a pull request structured with the error, the root cause, and the fix implemented. That structure matters: you can verify the reasoning in minutes instead of re-deriving it, and the PR becomes documentation of an incident that might otherwise live only in someone's memory.

Note the class of bug this catches: environment-specific configuration drift, where production and development silently diverge. Those are precisely the failures your local tests cannot see, and precisely what log-driven automation is positioned to find.

## Benefits of Automated Debugging

- **Proactive Monitoring**: Catches errors before you're even aware they exist
- **Time Savings**: Eliminates manual log hunting and debugging sessions
- **Clear Documentation**: Each fix comes with detailed explanations
- **Review Process**: Pull requests allow you to verify fixes before merging
- **Continuous Improvement**: Runs automatically to catch new issues as they arise

## Implementation Considerations

When setting up automated debugging workflows:

- Configure appropriate AWS permissions for CloudWatch access
- Set reasonable limits on the number of errors processed to stay within context windows
- Include logic to deduplicate similar errors
- Ensure the workflow has proper repository write permissions for creating pull requests
- Consider running the workflow during off-peak hours

This automated approach transforms debugging from a reactive, manual process into a proactive, automated system that keeps your applications running smoothly with minimal intervention.

## Key takeaways

- Production-only errors — often configuration drift — are expensive to find manually in logs and well suited to an agent.
- A scheduled GitHub Action can fetch the last 24 hours of CloudWatch logs, deduplicate errors, fix them, and open a pull request.
- The example fix corrected a mistyped model ID that existed only in production configuration.
- Keep the human at the merge decision; automate detection and first-draft fixes.
- Mind permissions, error-count limits, deduplication, and off-peak scheduling.

---

**Previous:** [Lesson 61: Parallelizing CLD Code](../61-parallelizing-CLD-code/README.md) · **Next:** [Lesson 63: Computer use](../63-computer-use/README.md) · [Back to module overview](../../README.md)
