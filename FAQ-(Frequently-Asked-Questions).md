## FAQ

### Q: Why am I getting the error message "Invalid or missing CivitAI API key, or early access restriction" when trying to download models?

**A:** This error usually occurs for one of the following reasons:

- You haven't set your CivitAI API key correctly.
- You're trying to access a model that is currently restricted to early access users, and your account doesn't have the required permissions.

Make sure your API key is entered correctly in the settings, and check the model's access status on CivitAI.

***

### Q: I can't update LoRA Manager via ComfyUI Manager.

**A:** This happens because ComfyUI Manager sometimes accidentally deletes the `.git` folder from certain custom nodes, which prevents normal updates.

To fix this, I’ve provided a `.git` recovery zip. Just download and extract it, then copy the `.git` folder into your LoRA Manager directory. After that, updates via ComfyUI Manager should work as expected.

[Download the .git recovery zip](https://drive.google.com/file/d/1g9wPFR6I7SPAf4W-sJQk0u3-85TEN3V9/view?usp=drive_link)

***


### Q: Can I connect a string to the input widget of the LoRA Loader node?

**A:** No, you can't. The widget behaves very differently from a standard input.

The input widget in the LoRA Loader node is designed for quick referencing of available LoRAs and displaying a visual interface for users to easily view and control them. A key feature is that changes made in the widget are instantly detected by the node—without needing to run the workflow.

In contrast, a standard input only provides its value when the workflow is actually executed.