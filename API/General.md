# General API Notes

Unless otherwise stated, all API calls require authentication. Currently, this authentication is handled via HTTP Basic, though this is likely going to change (soon).

For endpoints that accept JSON, make sure the `Content-Type: application/json` header is sent. jQuery should handle this automatically, but if manually making requests via Postman or such during testing, you may need to manually set this.