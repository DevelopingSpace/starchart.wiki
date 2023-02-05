## Overview ##

# Release 0.2 Workload

| Issue | Description | Status | Assignee |
| ----- | ----------- | ------ | -------- |
| Creating UI | Implementing UI that takes inspiration [Figma](https://www.figma.com/file/XAcnMIC1y4qumWinSalHI9/Starchart-UI?node-id=2175%3A3569&t=nNa9P6BxIFHxnKxg-1) template <br><ul><li> - [ ] Implementing login UI </li> <li> - [ ] Implementing Domain List UI </li> </ul> | Pending | Tymur, Mario | 


[Chakra UI](https://chakra-ui.com/) is a library that simplifies the process of creating the front-end of their website, by providing them with tools that are both easy to learn, and implement
<br /><br />

## Basic Usage ##

The snippet below displays the simplicity of creating a UI directly from the components

```js
import * as React from "react";
import { Box, Center, Image, Flex, Badge, Text } from "@chakra-ui/react";
import { MdStar } from "react-icons/md";

export default function Example() {
  return (
    <Center h="100vh">
      <Box p="5" maxW="320px" borderWidth="1px">
        <Image borderRadius="md" src="https://bit.ly/2k1H1t6" />
        <Flex align="baseline" mt={2}>
          <Badge colorScheme="pink">Plus</Badge>
          <Text
            ml={2}
            textTransform="uppercase"
            fontSize="sm"
            fontWeight="bold"
            color="pink.800"
          >
            Verified &bull; Cape Town
          </Text>
        </Flex>
        <Text mt={2} fontSize="xl" fontWeight="semibold" lineHeight="short">
          Modern, Chic Penthouse with Mountain, City & Sea Views
        </Text>
        <Text mt={2}>$119/night</Text>
        <Flex mt={2} align="center">
          <Box as={MdStar} color="orange.400" />
          <Text ml={1} fontSize="sm">
            <b>4.84</b> (190)
          </Text>
        </Flex>
      </Box>
    </Center>
  );
}
```

The image below is the output for the snippet above


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/934hslcbeflc9d05owkb.png)


Unlike before, where developers have to spend a considerable amount of times aligning the contents of a card. Now they are able to directly influence the UI from the components itself. This also lessen the time spent of newer developers when it comes to working with the front-end's UI


## Notable Features ##

### Custom Components ###
---

The library provides its developers a multitude of pre-made components, that can cut developer's time when designing the front-end

<br/>

#### Feedback ####

The library provides its users the ability to send alert notifications through the use of the [alert](https://chakra-ui.com/docs/components/alert) component

```js
<Alert status='error'>
  <AlertIcon />
  <AlertTitle>Your browser is outdated!</AlertTitle>
  <AlertDescription>Your Chakra experience may be degraded.</AlertDescription>
</Alert>
```

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/rw6iuij4bwd7yb93hzw9.png)

<br/>

#### Form ####

Other features such as forms are also available. This can range from a simple [button](https://chakra-ui.com/docs/components/button) to a [select](https://chakra-ui.com/docs/components/select) form

```js
<Select placeholder='Select option'>
  <option value='option1'>Option 1</option>
  <option value='option2'>Option 2</option>
  <option value='option3'>Option 3</option>
</Select>
```


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/d5jidi3p2hozmbbcb7ob.png)

Having pre-made components helps developers managing their time, and also allows newly contributors to apply changes to each component's design


### ChakraBaseProvider ###
---

According to [chakra-ui](https://chakra-ui.com/getting-started), the size of the component themes are one of the major factors for large initial JavaScript payload.

With the release of `v2.4.2`, developers can now select the components that they want the theme to be allocated towards, simply by using `extendBaseTheme`

```js
import { ChakraBaseProvider, extendBaseTheme } from '@chakra-ui/react'
// `@chakra-ui/theme` is a part of the base install with `@chakra-ui/react`
import chakraTheme from '@chakra-ui/theme'

const { Button } = chakraTheme.components

const theme = extendBaseTheme({
  components: {
    Button,
  },
})

function App() {
  return (
    <ChakraBaseProvider theme={theme}>
      <Component {...pageProps} />
    </ChakraBaseProvider>
  )
}
```

<br>

There are a myriad more of features presented by the [library](chakra-ui.com). Down below are the list of all features it provides, and their respective description

| Feature | Description |
|---|---|
| [Style Props](https://chakra-ui.com/docs/styled-system/style-props) | Stylize component by simply passing props |
| [Gradient](https://chakra-ui.com/docs/styled-system/gradient) | Transitioning between two or more color |
| [Color Mode](https://chakra-ui.com/docs/styled-system/color-mode) | Allow developers to set up the color mode of an application between `dark`, `light`, `system`, or `custom` |
| [CSS Variables](https://chakra-ui.com/docs/styled-system/css-variables) | Automatically converts theme tokens to CSS variables so the developer don't have to |
| [Semantic Tokens](https://chakra-ui.com/docs/styled-system/semantic-tokens) | Values of tokens are changed depending on the environment they are in |
| [Responsive Styles](https://chakra-ui.com/docs/styled-system/responsive-styles) | Provides objects and array to contain values for a more responsive styles |
| [Chakra Factory](https://chakra-ui.com/docs/styled-system/chakra-factory) | An object of chakra enabled JSX elements, and a function that provides custom component's to receipt chakra styled props |
| [CLI](https://chakra-ui.com/docs/styled-system/cli) | TBD |
| [Global Styles](https://chakra-ui.com/docs/styled-system/global-styles) | Provides a global stylize for any elements globally. Developers can also manually stylize elements from other libraries |
| [Layer Styles](https://chakra-ui.com/docs/styled-system/text-and-layer-styles) | Save stylizes re-usable attributes to the `layerStyle` prop |
| [Text Styles](https://chakra-ui.com/docs/styled-system/text-and-layer-styles) | Store attributes for stylizing text components such as `h1`, `h2` towards the `textStyle` prop |
| [The `sx` Prop](https://chakra-ui.com/docs/styled-system/the-sx-prop) | TBD |
| [RTL Support](https://chakra-ui.com/docs/styled-system/rtl-support) | Provides support for different style of reading |


