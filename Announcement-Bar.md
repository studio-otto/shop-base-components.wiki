```vue
import { AnnouncementBar } from '@studio-otto/shop-base-components'

<announcement-bar
  :enabled="true"
  backgroundColor="#220e89"
  textColor="#FFF"
  :slides="[
    { url: `https://google.com`, text: 'Hello world' },
    { url: `https://github.com`, text: 'Lorem ipsum dolor sit amet' }
  ]"
/>
```