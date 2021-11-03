### Params
**klaviyo-id**  
* STRING  
* _Klaviyo List ID found at List > Settings_  

**submit-text**  
* STRING
* Default — "Sign Up"

**input-placeholder**  
* STRING  
* Default — "Email"


***

### Example
```
import { KlaviyoSignup } from '@studio-otto/shop-base-components'

<KlaviyoSignup
   klaviyo-id="RhdV9B"
   submit-text="→"
   input-placeholder="Email Address"
   @handleSuccess="handleSuccess"
/>
```