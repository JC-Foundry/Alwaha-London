FROM mcr.microsoft.com/dotnet/aspnet:11.0

WORKDIR /app

COPY publish/ ./

ENV ASPNETCORE_ENVIRONMENT=Production \
    TZ=Europe/London

USER $APP_UID

EXPOSE 8443

ENTRYPOINT ["dotnet", "AlwahaManagement.dll"]