#

##

###

#### project steup db

[]https://github.com/proyecto26/projectx/blob/develop/docs/backend/README.md

```
npx create-nx-workspace projectx --preset=nest
cd projectx
```

```
npx nx g @nx/nest:lib libs/models
npm add @nestjs/swagger class-validator class-transformer lodash @2toad/profanity

npx nx g @nx/nest:lib libs/backend/db
npm add -D prisma
npm add @prisma/client
cd libs/backend/db
npx prisma init

npx nx g @nx/nest:lib libs/backend/core
npm add -D @types/bcrypt
npm add bcrypt @nestjs/config body-parser helmet express-rate-limit

npm add nestjs-pino pino-http pino-pretty uuid @nestjs/terminus lodash
```

####

npx create-nx-workspace@latest content-negotation --package-manager=pnpm
