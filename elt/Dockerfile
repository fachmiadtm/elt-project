FROM python:3.12-slim

RUN apt-get update && apt-get install -y postgresql-client cron

COPY start.sh  /app/start.sh
COPY elt_script.py .

WORKDIR /app

RUN echo "0 3 * * * python /app/start.sh" | crontab -

CMD [ "python", "elt_script.py" ]