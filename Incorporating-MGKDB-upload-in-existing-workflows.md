The standard way to run the module `mgk_uploader` is via the terminal. This involves responding to the prompts in the terminal. Given the large number of metadata entries, this might be quite cumbersome, especially for large number of uploads.

To facilitate faster upload, the `mgk_uploader` file can be run with an argument . We provide a sample template file [template_user_input.yaml](https://github.com/Sapientai/MGKDB/blob/develop/template_user_input.yaml). 
This file contains two sets of fields: `user_input` and `metadata`.
Users must keep all the fields in these. Certain metadata entries (such as `time_uploaded`) are added automatically during upload, so these should remain empty.

For more information about the Metadata, please refer to this page [Metadata-details](https://github.com/Sapientai/MGKDB/wiki/Metadata-details)

