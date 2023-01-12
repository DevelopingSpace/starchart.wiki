# Chakra UI (React Library) #
---

[Chakra UI](https://chakra-ui.com/) is a library that allows its developers to have an easier time creating the UI of their ReactJs website, by providing them with components that are both easy to use and customize.
<br /><br />
### Basic Usage ###
---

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


### Notable Features ###
---
<br /><br />
#### Custom Components ####
---

Chakra UI provides components for multitude of use
<br/>

##### Feedback #####

The library provides its users the ability to send alert notifications through the use of the `Alert` component

```js
<Alert status='error'>
  <AlertIcon />
  <AlertTitle>Your browser is outdated!</AlertTitle>
  <AlertDescription>Your Chakra experience may be degraded.</AlertDescription>
</Alert>
```

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/rw6iuij4bwd7yb93hzw9.png)


##### Form #####

Other features such as forms are also available. This can range from a simple `button` to a `select` form

###### Button ######

```js
<Stack spacing={4} direction='row' align='center'>
  <Button colorScheme='teal' size='xs'>
    Button
  </Button>
  <Button colorScheme='teal' size='sm'>
    Button
  </Button>
  <Button colorScheme='teal' size='md'>
    Button
  </Button>
  <Button colorScheme='teal' size='lg'>
    Button
  </Button>
</Stack>
```

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5bgpc8sd7a7kuz8xwhj7.png)
<br/>
###### Select ######

```js
<Select placeholder='Select option'>
  <option value='option1'>Option 1</option>
  <option value='option2'>Option 2</option>
  <option value='option3'>Option 3</option>
</Select>
```


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/d5jidi3p2hozmbbcb7ob.png)

