FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
WORKDIR /src

COPY ["FilmsAggregator.API/FilmsAggregator.API.csproj", "FilmsAggregator.API/"]
RUN dotnet restore "FilmsAggregator.API/FilmsAggregator.API.csproj" -a $TARGETARCH
COPY . .

WORKDIR "/src/FilmsAggregator.API"
RUN dotnet publish "FilmsAggregator.API.csproj" -a $TARGETARCH --no-restore -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
COPY --from=build /app/publish .

USER $APP_UID
ENTRYPOINT ["dotnet", "FilmsAggregator.API.dll"]