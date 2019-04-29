## What is it for?

This decorator allows you to modify a field for a Graphql type and apply specific logic around it.
A decorator for PostGraphile's [makeWrapResolversPlugin](https://www.graphile.org/postgraphile/make-wrap-resolvers-plugin/).

## Decorator Parameters
Decorator takes a single parameter of type `WrapResolverOptions`
```typescript
interface WrapResolverOptions {
  fieldName: string;
  // PostGraphile specific options
  childColumns?: Array<{ column: string; alias: string }>;
  siblingColumns?: Array<{ column: string; alias: string }>;
}
```

## Method Parameters

Visit [PostGraphile's](https://www.graphile.org/postgraphile/make-wrap-resolvers-plugin/) docs, for more information about the parameters.
```typescript
@WrapResolver({ fieldName: 'email' })
public alterEmail(
  resolve: GraphQLFieldResolver,
  user: any,
  args: any,
  context: any,
  resolveInfo: GraphQLResolveInfo,
) {
...
}
```
## Example

We can use the `WrapResolver` to easily prevent the user's email for being shown, by returning null if the user requesting the field is not the same as the user for which the email was requested. (Note that the email is still retrieved from the database, it is just not returned to the user.)

**Note:** This example was taken from the [PostGraphile](https://www.graphile.org/postgraphile/make-wrap-resolvers-plugin/) docs, and updated to be used with the decorators.
```typescript
@SchemaType({ typeName: 'User'})
export class UserType {

  @WrapResolver({ fieldName: 'email', siblingColumns: [{ column: "id", alias: "$user_id" }] })
  public alterEmail(resolve: GraphQLFieldResolver, user: any, args: any, context: any) {

    if (context.jwtClaims.user_id !== user.$user_id) {
      return null;
    } else {
      return resolver();
    }
  }
}
```