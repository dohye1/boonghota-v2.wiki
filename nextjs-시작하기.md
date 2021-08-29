1. `npm install --save next react react-dom`
2. edit package.json
`"scripts": {
    "dev": "next"
  },`

3. `npm run dev` > Error
> Couldn't find a `pages` directory. Please create one under the project root

이런 에러가뜬다
왜냐? nextjs는 프레임워크이고, 프레임워크는 규칙이있음
nextjs는 pages라는 폴더로 라우트를 관리하고있기때문에 무조건 pages라는 폴더가 있어야한다


https://brunch.co.kr/@hee072794/81