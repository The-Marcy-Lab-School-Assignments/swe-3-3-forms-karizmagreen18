# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**

Accessibility is creating websites and applications that all people can use, including those with disabilities. It matters because it ensures everyone has equal access to information and can interact with content regardless of their abilities. For example, if a user is blind, we can use screen readers so they can listen to the content on a web page. Another way we can make a web page accessible is by using clear labels for form inputs. Labels make form inputs more accessible by clearly telling users what information is required, which helps people using screen readers understand each input field.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**

The id attribute is used to uniquely identify an element so it can be selected in JavaScript, like with getElementById, and it also connects a label to an input. The name attribute is used to identify form data when it is submitted. The for attribute is used on a label to link it to an input by matching the input’s id, which improves accessibility and lets users click the label to focus on the input.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**

We use specific input types like type="email" or type="number" instead of type="text" because they provide built-in validation and improve user experience. For example, type="email" ensures the user enters a properly formatted email, and type="number" restricts input to numbers. These types also help browsers show the correct keyboard on mobile and make it easier for JavaScript to work with clean, expected data.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**

A real example of a web application that uses a form is Vogue. When a user signs up for their newsletter, they fill out a form with information like their email address. Once the form is submitted, that data is sent to the server, where it is stored so the company can send updates, articles, and fashion news directly to the user’s inbox.

