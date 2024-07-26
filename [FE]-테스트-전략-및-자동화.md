# 테스트 전략

1. 스토리북을 활용한 UI test
   - [storybook](https://669f53dd6ca5a3b12acf68a6-dxnxabzczs.chromatic.com/?path=/docs/components-inoutitem--docs)
    
2. custom hook 테스트 (jest)
3. 컴포넌트 테스트 (RTL / msw)


# 테스트 자동화
   - workflow를 활용하여 pull request 이벤트가 일어났을 때, ```npm run test```을 통해 자동으로 테스트가 실행되도록 했으며, 추후에 테스트에 통과해야 merge를 할 수 있도록 구축할 예정입니다.