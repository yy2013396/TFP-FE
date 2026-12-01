# 🛡️ Cleans

아동·청소년이 혐오·선정·폭력 콘텐츠에 노출되는 것을 줄이기 위해 만든 **SNS 콘텐츠 필터링 서비스**입니다.  
텍스트 분류 모델과 이미지 분류 모델을 웹 서비스에 연결해 피드·채팅·이미지 콘텐츠를 필터링합니다.

## Tech Stack

**Frontend**  
`React` `Axios` `Socket.IO` `Styled Components`

**Project Architecture**  
`NestJS` `Python` `TensorFlow` `BERT` `ResNet`

## Architecture

![Architecture](./images/architecture.png)

## Key Features

- Facebook API로 불러온 피드의 혐오 표현 분류 및 필터링
- WebSocket 채팅에서 선정적·폭력적 문구 분류
- 이미지 분류 모델을 활용한 폭력 이미지 판별
- 분류 결과를 React UI에 반영해 콘텐츠 노출 제어

## Project Repositories

- Frontend: https://github.com/TwitFilterProject/TFP-FE
- Backend: https://github.com/TwitFilterProject/TFP-BE
- Hate BERT Model: https://github.com/TwitFilterProject/TFP-Bert-Hate
- Sexual BERT Model: https://github.com/TwitFilterProject/TFP-Bert-Sexual
- Violence Image Model: https://github.com/TwitFilterProject/TFP-ResNet-Violence

## Project Info

- Period: 2024.05.12 - 2024.06.21
- Team: 4 members

## Run

```bash
npm install
npm start
```

## License

MIT License

Copyright (c) 2024 김서윤

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
