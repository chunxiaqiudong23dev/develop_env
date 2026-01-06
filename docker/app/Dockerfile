FROM maven:3.9.6-eclipse-temurin-17

WORKDIR /workspace

COPY settings.xml /usr/share/maven/conf/settings.xml
# RUN chown -R vscode:vscode /home/vscode/.m2

# DevTools用のファイル監視を安定させる
ENV SPRING_DEVTOOLS_RESTART_ENABLED=true

ENV HTTP_PROXY="http://JEJP1PRFP001.sgn.suntory.co.jp:9400"
ENV HTTPS_PROXY="http://JEJP1PRFP001.sgn.suntory.co.jp:9400"
ENV NO_PROXY=localhost,127.0.0.1

CMD ["mvn", "spring-boot:run"]
# CMD ["tail", "-f", "/dev/null"]
